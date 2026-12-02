# Service-Level Assertions for Deployed Resources

This document explains, starting from the basics, why we need to check deployed
resources at the service level, and proposes one design that serves two projects:

- **The AWS Emulator**, which emulates AWS service APIs, including CloudFormation.
- **The Direct Deployment Engine**, which will deploy CDK apps by calling service
  APIs directly, without CloudFormation. It is in the design phase.

The research behind this document was done for the emulator only. The parts that
apply to the Direct Deployment Engine are design proposals and have not been tested.

Only publicly available sources are used.

## 1. The building blocks

### 1.1 A template is a request

A CDK app synthesizes a CloudFormation template. The template lists resources and
the settings each one should have. For example:

```yaml
MyBucket:
  Type: AWS::S3::Bucket
  Properties:
    VersioningConfiguration:
      Status: Enabled
```

This says "create an S3 bucket with versioning turned on". It is a request, not a
record of what exists.

### 1.2 A deployer turns the request into calls to services

Something has to read the template and create the resources. We call that the
**deployer**. Today the deployer is CloudFormation. CloudFormation calls the S3 API
to create a bucket, then calls it again to turn versioning on.

The Direct Deployment Engine would be a second deployer. It would make the same
kind of service calls itself.

### 1.3 Every created resource gets an ID

Each resource in the template has a **logical ID** (`MyBucket` above). When the
resource is created, it also gets a **physical ID**, the name or identifier the
service knows it by. There are two cases:

- **The service assigns it.** EC2 returns `i-0abc123` for a new instance. KMS
  returns a key ID for a new key.
- **The deployer chooses it and the service accepts it.** If the template does not
  set `BucketName`, CloudFormation generates one, such as
  `mystack-mybucket-1a2b3c`, and creates the bucket with that name.

In both cases the deployer learns the physical ID from the create call and must
record it, because it needs the ID later to update or delete the resource.

### 1.4 The service is the source of truth

The only reliable way to know whether the bucket has versioning turned on is to ask
S3 (`GetBucketVersioning`). A deployer saying "success" means it believes it did
the work. It does not prove the settings reached the service.

## 2. The problem

### 2.1 "Deploy succeeded" is what most tests check

The AWS Emulator has 759 behavioral checks for CloudFormation across 61
directories:

| Measure | Count | Share |
|---|---|---|
| Checks that deploy something | 477 | |
| Checks that read a resource back through a service API | 280 | |
| Checks that assert at least one configuration property on a service | 158 | 21% |
| Average property-level coverage in those checks | | 16% |

Most checks therefore pass as long as CloudFormation reports success. An emulator
that accepted a template and silently ignored half the settings would still pass
most of them. Separately, 70% of the 30 properties used most often in CDK
integration tests are not asserted in the CloudFormation checks at all.

### 2.2 CDK's integration tests don't fill the gap

The CDK repositories contain many deployable test stacks. About 80% of the
construct library's integration tests do not assert anything about deployed
resources. The rest use `@aws-cdk/integ-tests-alpha` (`awsApiCall()`,
`waitForAssertions()`), and those assertions are mostly data-plane checks (start
an execution, put an object, receive a message). Only a few check how a resource is
configured.

These stacks are useful as things to deploy. They are not a useful source of
assertions.

### 2.3 The template alone is not the answer key

To check a resource, we need to know what its settings should be. The template
doesn't fully say:

- It contains unresolved references (`Ref`, `Fn::GetAtt`, `Fn::Sub`), conditions
  and parameters.
- Some values only exist at deploy time. For example, an EC2 AMI ID may come from
  an SSM parameter that is never written back into the template, either locally or
  in the copy CloudFormation stores.

So we first need a **resolved template**: the template with every reference,
condition and parameter replaced by its actual value.

### 2.4 A second deployer has the same problem

The Direct Deployment Engine will also claim "success" after a deploy. It needs the
same checks: did each setting actually reach the service? Building separate checks
for each project would duplicate the work and let the two drift apart.

## 3. What a solution must do

1. **Check at the service level.** Read each resource back through its own service
   API, not through CloudFormation or Cloud Control API.
2. **Focus on the control plane** (how a resource is configured, such as a Lambda
   function's name, code and description). Data-plane behavior (does the code run?)
   is covered by SimParityCorpus.
3. **Follow the tenets:**
   - Prefer accuracy over consistency when *generating* assertions.
   - Prefer determinism over pass rate when *running* assertions. A failing run
     should fail the same way every time.
   - Avoid adding work for open-source contributors.
4. **Work for both deployers** while putting as few constraints as possible on the
   Direct Deployment Engine, whose design is still open.

## 4. Options considered

These are summarized from the emulator research.

| Option | Idea | Why not chosen |
|---|---|---|
| 1. Cloud Control API | Read every resource through the generic `GetResource` call | Tests Cloud Control, not the service APIs. The emulator barely supports it. It is built on CloudFormation resource handlers, so it can't check a deployer that bypasses CloudFormation. |
| 2. Generated map | Derive each property's read call from the CloudFormation schema, service reference and Smithy model, using scoring heuristics | Matches are often weak, such as `VersioningConfiguration` to `GetBucketVersioning`. Special cases have to go into the shared generator, where they can affect other services. |
| 3. LLM assertions per test | Generate an assertion file for each integration test | Better coverage, but the number of files grows with the number of tests, and each new or changed test needs regenerating. |
| **4. Checker per resource type** | **One checker per resource type, written with LLM help and reviewed once** | **Chosen** |
| 5. LLM at run time | An agent checks resources after each run | Not deterministic. Hard to debug. Can hide regressions. |

## 5. The solution

### 5.1 Checkers, one per resource type

For each CloudFormation resource type (`AWS::S3::Bucket`, `AWS::Lambda::Function`,
and so on) there is one TypeScript checker. It takes:

- the resolved properties of one resource, and
- that resource's physical ID.

It calls the service's read APIs and reports each property as **pass**, **fail** or
**gap** (not yet supported).

A checker can make several calls when the service needs them. For example, an IAM
managed policy needs `GetPolicy` to find the default version, then
`GetPolicyVersion` to read the document.

Checkers are written with LLM help, using the public CloudFormation schema, service
reference and Smithy model as context, and then reviewed. After that they are fixed
code, so runs are deterministic. A special case for one service stays in that
service's checker.

Checkers are reused across every test that uses that resource type. New tests
usually need no new checker. A missing checker or property shows up as a gap and
becomes a backlog item, not work for the contributor.

In the emulator probe, checkers verified every property across the ConstructHub,
Telemetry and Atmosphere stacks: 576 resources and 2,752 property checks. The one
failure was caused by an account-wide setting shared between apps.

### 5.2 The template resolver

The resolver turns a template into a resolved template. It builds on existing
open-source code: the template evaluator in `aws-cdk-cli`'s toolkit-lib, used by
hotswap deployments (see aws/aws-cdk-cli#2074 for gaps being filled), and the
Amplify Gen 2 migration resolvers.

To resolve references, the resolver needs to know which physical ID belongs to each
logical ID. It reads any other values it needs, such as ARNs for `Fn::GetAtt`, from
the services themselves.

The resolver is part of the test tooling, not of any deployer. If a deployer's own
resolution has a bug, such as picking the wrong branch of an `Fn::If`, the check
catches it instead of inheriting it.

### 5.3 The ID file: the only thing a deployer provides

After a deploy, the deployer writes a JSON file that maps each logical ID to its
physical ID:

```json
{
  "MyBucket": "mystack-mybucket-1a2b3c",
  "MyFunction": "arn:aws:lambda:us-east-1:123456789012:function:mystack-MyFunction-xyz"
}
```

- **CloudFormation:** a small adapter reads the stack with
  `describe-stack-resources` and writes the file.
- **Direct Deployment Engine:** the engine writes the file. It learns each ID from
  the create calls it makes (section 1.3).

This is the only requirement on a deployer. In particular, the deployer does not
need to:

- create a CloudFormation stack,
- use a particular language or import a shared library,
- produce a resolved template,
- report attribute values,
- support custom resources or Lambda (which `integ-tests-alpha` assertions need),
- name or tag resources the way CloudFormation does.

We considered dropping the ID file and finding resources by searching the account.
That fails when a test has two resources of the same type, it finds resources using
the same settings we want to check, and it isn't deterministic.

### 5.4 Real AWS as the answer key

Each test stack is deployed once to real AWS through CloudFormation, and two files
are recorded for each stack:

- `<Stack>.resolved.json`: the resolved template, normalized.
- `<Stack>.checks.json`: every property checked and its result.

Normalization replaces account IDs, regions, physical IDs and other per-deploy
values with placeholders. It also drops things one deployer adds that another may
not: CloudFormation's `aws:cloudformation:*` tags and generated names. Without that,
the Direct Deployment Engine would fail checks for doing things differently from
CloudFormation rather than for getting them wrong.

### 5.5 Putting it together

```
                 CDK integration test (template)
                              │
          ┌───────────────────┼────────────────────┐
          ▼                   ▼                    ▼
   Real AWS via        Emulator via         Direct Deployment
   CloudFormation      CloudFormation       Engine
          │                   │                    │
          └──────── ID file (logical → physical) ──┘
                              │
                              ▼
                 Template resolver (shared)
                              │
                              ▼
          Checkers, one per resource type (shared)
                              │
                              ▼
       Results compared with the real-AWS answer key
```

Reading the results:

| Real AWS | Emulator | Direct Deployment Engine | Meaning |
|---|---|---|---|
| pass | pass | pass | Correct everywhere |
| pass | fail | pass | Emulator bug |
| pass | pass | fail | Direct Deployment Engine bug |
| pass | fail | fail | Probably an emulator bug, if the engine run was on the emulator; run the engine on real AWS to confirm |
| gap | gap | gap | Missing checker or property; backlog item |

The rule: anything that depends on a particular deployer goes into that deployer's
ID file, and everything else is shared.

## 6. Plan

1. **Emulator (can start now).** Build the resolver, the CloudFormation adapter and
   checkers for the most-used resource types. Record the real-AWS answer key for the
   CDK integration tests.
2. **Direct Deployment Engine design.** Add one requirement to the engine design:
   after a deploy, write the logical-to-physical ID map as JSON.
3. **Direct Deployment Engine testing.** Once the engine can deploy, run the same
   checkers against the same answer key.

## 7. Open questions and risks

- **Not tested on the Direct Deployment Engine.** Section 5 is a proposal for the
  engine. Check it on a few simple stacks (S3 bucket, Lambda function, IAM role) as
  soon as the engine can deploy them.
- **Deployer-specific defaults.** CloudFormation fills in some defaults through its
  resource handlers. If the engine doesn't, decide whether the engine should match
  CloudFormation or the checks should accept both.
- **Non-deterministic synthesis.** Some apps generate values at synth time. They
  can be detected by synthesizing twice and comparing. The construct library's
  integration tests are not expected to do this.
- **Resources with no usable read API.** Report them as gaps rather than silently
  skipping them, so coverage numbers stay honest.
- **Where the code lives.** Checkers are run by `integ-runner`, which is in
  `aws/aws-cdk-cli`. The ID-file interface lets the Direct Deployment Engine's test
  harness call the same checkers.
