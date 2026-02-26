# Complete Guide to TypeScript, AWS CDK, and Infrastructure-as-Code

**For Cloud Engineers Learning Programming**  
**Date:** February 2026  
**Version:** 1.0  
**Note:** This guide uses generic examples for educational purposes

---

## 📚 Table of Contents

1. [Introduction](#introduction)
2. [TypeScript Basics](#typescript-basics)
3. [Understanding AWS CDK](#understanding-aws-cdk)
4. [How TECore Code is Organized](#how-tecore-code-is-organized)
5. [Reading a Stack File](#reading-a-stack-file)
6. [GitHub Workflows Explained](#github-workflows-explained)
7. [How Everything Connects](#how-everything-connects)
8. [NAG Suppressions](#nag-suppressions)
9. [Quick Reference Guide](#quick-reference-guide)

---

## 1. Introduction

### What is This Guide?

This guide teaches you how to **read and understand** TypeScript code used in AWS CDK (Cloud Development Kit) for infrastructure-as-code. Think of it as learning a new language where you can write down AWS infrastructure as code instead of clicking in the AWS Console.

### Who is This For?

- Cloud engineers who understand AWS services (VPC, EC2, S3, etc.)
- People who want to understand how CDK defines infrastructure
- Anyone learning to read TypeScript code for the first time

### What You'll Learn

- How to read TypeScript code (imports, exports, classes, etc.)
- What AWS CDK stacks do and how they deploy resources
- How GitHub Actions workflows trigger deployments
- How all the files connect together in a CDK project

---

## 2. TypeScript Basics

### What is TypeScript?

TypeScript is JavaScript with **types**. A "type" tells the computer what kind of data something is:
- A number: `42`
- Text (string): `"hello"`
- True/false (boolean): `true`
- An AWS resource: `SecurityGroup`, `VPC`, etc.

**Why types?** They catch mistakes before you deploy. If you try to pass a number where text is expected, TypeScript will warn you.

---

### Key TypeScript Concepts with Real TECore Examples

#### 1. **import** - Bringing Code From Other Files

Think of `import` like calling a colleague for help. You're bringing in code that someone else wrote.

```typescript
// From a real CDK stack example
import { StackProps } from "aws-cdk-lib";
import { Construct } from "constructs";
import * as organizations from "aws-cdk-lib/aws-organizations";
import { NagSuppressions } from "cdk-nag";
import * as fs from "fs";
```

**What each line means:**

```typescript
import { StackProps } from "aws-cdk-lib";
```
- **"aws-cdk-lib"** is a library (collection of pre-written code)
- **StackProps** is a specific piece of code we want from that library
- **{ }** means "get these specific things" (like ordering specific items from a menu)

```typescript
import * as organizations from "aws-cdk-lib/aws-organizations";
```
- **import *** means "import everything"
- **as organizations** means "call it 'organizations' in this file"
- Now you can use `organizations.CfnPolicy` to create an SCP

```typescript
import * as fs from "fs";
```
- **fs** is the "filesystem" library for reading files
- Used to read SCP policy JSON files from disk

---

#### 2. **export** - Sharing Code With Other Files

`export` is the opposite of `import`. You're making your code available for others to use.

**Example from common/index.ts:**
```typescript
export * from './constructs';
export * from "./stacks";
```

**What this means:**
- "Take everything from the `constructs` folder and make it available"
- "Take everything from the `stacks` folder and make it available"
- Now other files can `import` from this module

**Example from scp-baseline-stack.ts:**
```typescript
export interface ScpBaselineStackProps extends StackProps {
    organizationId?: string;
    organizationName?: "Enterprise" | "Enterprise_Dev";
}

export class ScpBaselineStack extends BaseStack {
    // Stack implementation
}
```

**What this means:**
- Other files can now import and use `ScpBaselineStackProps` and `ScpBaselineStack`
- Without `export`, these would be private to this file only

---

#### 3. **interface** - A Contract for Data Structure

An `interface` is like a form with required fields. It defines what data must look like.

**Example from a policy management stack:**
```typescript
export interface PolicyStackProps extends StackProps {
    organizationId?: string;
    organizationName?: "Production" | "Development" | "Staging";
    environment?: "Commercial" | "GovCloud";
    rootOuId?: string;
    testPolicyNames?: string[];
}
```

**Breaking it down:**

```typescript
interface ScpBaselineStackProps
```
- **interface** = "I'm defining a data structure"
- **ScpBaselineStackProps** = name of this structure

```typescript
extends StackProps
```
- **extends** = "include all fields from StackProps, plus add my own"
- Like inheriting characteristics from a parent

```typescript
organizationId?: string;
```
- **organizationId** = field name
- **?** = optional (the `?` means "you don't have to provide this")
- **string** = type of data (text)

```typescript
organizationName?: "Enterprise" | "Enterprise_Dev" | "Enterprise_Extended";
```
- **|** = "or" (pipe symbol)
- This field can ONLY be one of these three exact values
- TypeScript will error if you try to use "InvalidName"

```typescript
testScpNames?: string[];
```
- **string[]** = array (list) of strings
- Example: `["Policy1", "Policy2", "Policy3"]`

---

#### 4. **class** - A Blueprint for Creating Things

A `class` is a blueprint. Like architectural plans for a house. You can build many houses from the same plans.

**Example from a policy management stack:**
```typescript
export class PolicyStack extends BaseStack {
    public readonly policies: Map<string, organizations.CfnPolicy> = new Map();

    constructor(scope: Construct, id: string, props: PolicyStackProps = {}) {
        super(scope, id, props);
        
        // Stack implementation code here
    }
}
```

**Breaking it down:**

```typescript
export class ScpBaselineStack
```
- **class** = "I'm defining a blueprint"
- **ScpBaselineStack** = name of the blueprint

```typescript
extends BaseStack
```
- **extends** = "inherit all behavior from BaseStack"
- Like saying "This is a Stack, but with extra features"

```typescript
public readonly scpPolicies: Map<string, organizations.CfnPolicy> = new Map();
```
- **public** = "anyone can see this"
- **readonly** = "cannot be changed after creation"
- **scpPolicies** = variable name
- **Map** = a dictionary/lookup table data structure
- **= new Map()** = create a new empty Map

---

#### 5. **constructor** - The Initialization Function

The `constructor` runs when you create a new instance of a class. It's like the "setup" phase.

**Example:**
```typescript
constructor(scope: Construct, id: string, props: PolicyStackProps = {}) {
    super(scope, id, props);
    
    const orgName = props.organizationName || "Production";
    const env = props.environment || "Commercial";
    
    const policiesDir = path.join(process.cwd(), "policies", orgName, env);
    
    // More setup code...
}
```

**Breaking it down:**

```typescript
constructor(scope: Construct, id: string, props: ScpBaselineStackProps = {})
```
- **scope** = where this stack lives (usually the CDK app)
- **id** = unique name for this stack
- **props** = configuration options
- **= {}** = default to empty object if no props provided

```typescript
super(scope, id, props);
```
- **super** = "call the parent class's constructor"
- Must be first line in constructor when extending a class

```typescript
const orgName = props.organizationName || "Enterprise";
```
- **const** = "create a constant variable" (cannot be reassigned)
- **||** = "or" (if props.organizationName is undefined, use "Enterprise")

---

#### 6. **const, let, var** - Variables

Variables are storage boxes for data.

**const** - Cannot be reassigned (most common in CDK)
```typescript
const vpc = new Vpc(this, 'MyVpc', { cidr: '10.0.0.0/16' });
// vpc = something else;  ← This would error!
```

**let** - Can be reassigned
```typescript
let counter = 0;
counter = 1;  // ← This is fine
counter = 2;  // ← Also fine
```

**var** - Old way, avoid using (has weird scoping rules)

**TECore uses `const` almost everywhere** because you don't want to accidentally reassign AWS resources!

---

#### 7. **Types** - Telling TypeScript What Data to Expect

```typescript
const accountId: string = "111122223333";
const isProduction: boolean = true;
const port: number = 443;
const subnets: string[] = ["subnet-abc123", "subnet-def456"];
```

**Why specify types?**
TypeScript can often figure out types automatically:
```typescript
const accountId = "123456789012";  // TypeScript knows this is a string
```

But for function parameters and interfaces, you must specify:
```typescript
function createVpc(cidr: string, name: string): Vpc {
    // ...
}
```

---

## 3. Understanding AWS CDK

### What is AWS CDK?

**CDK = Cloud Development Kit**

Instead of writing CloudFormation JSON/YAML (configuration files), you write **code** that generates CloudFormation.

**Why CDK?**
- **Less repetition** - Loops, functions, and variables
- **Type safety** - Catch errors before deploying
- **Reusable** - Build once, use many times

---

### Key CDK Concepts

#### 1. **Stack** - A Deployable Unit

A **Stack** is a collection of AWS resources that are deployed together. Like a CloudFormation stack.

**Example from a policy management stack:**
```typescript
export class PolicyStack extends BaseStack {
    constructor(scope: Construct, id: string, props: PolicyStackProps = {}) {
        super(scope, id, props);
        
        // Create SCP policies
        const policy = new organizations.CfnPolicy(this, 'MyPolicy', {
            name: 'MyPolicyName',
            type: 'SERVICE_CONTROL_POLICY',
            content: JSON.stringify(policyDocument),
        });
    }
}
```

**What happens when you deploy this stack?**
1. CDK converts this TypeScript code to CloudFormation template
2. CloudFormation creates the AWS resources (SCP policies)
3. Stack appears in CloudFormation console

---

#### 2. **Construct** - A Cloud Component

A **Construct** is any cloud component: a VPC, S3 bucket, Lambda function, etc.

**Three levels of Constructs:**

**L1 (Level 1) - CloudFormation Resources**
```typescript
new organizations.CfnPolicy(this, 'MyPolicy', {
    name: 'PolicyName',
    type: 'SERVICE_CONTROL_POLICY',
    content: JSON.stringify(policyDoc),
});
```
- **CfnPolicy** = CloudFormation Policy (L1 construct)
- Maps directly to CloudFormation `AWS::Organizations::Policy`
- Most control, but most verbose

**L2 (Level 2) - Nice Wrappers**
```typescript
new s3.Bucket(this, 'MyBucket', {
    encryption: s3.BucketEncryption.S3_MANAGED,
    versioned: true,
    blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
});
```
- **Bucket** = L2 construct with smart defaults
- Automatically enables best practices
- Easier to use than L1

**L3 (Level 3) - Patterns**
```typescript
new s3deploy.BucketDeployment(this, 'DeployWebsite', {
    sources: [s3deploy.Source.asset('./website')],
    destinationBucket: bucket,
});
```
- Combines multiple resources for common use cases
- "Deploy a static website" instead of managing individual resources

---

#### 3. **Props** - Configuration Options

**Props** (short for "properties") are the configuration you pass to a construct.

**Example:**
```typescript
interface PolicyStackProps extends StackProps {
    organizationId?: string;
    organizationName?: "Production" | "Development";
    rootOuId?: string;
}

// Using the props:
const stack = new PolicyStack(app, 'MyStack', {
    organizationId: 'o-1234567890',
    organizationName: 'Production',
    rootOuId: 'r-abcd',
});
```

**Why props?**
- Make stacks reusable
- Same stack code works for dev, test, and prod
- Just pass different props!

---

#### 4. **Stage** - A Group of Stacks

A **Stage** groups related stacks for a specific AWS account or environment.

**Example from a management account stage:**
```typescript
export class ManagementAccount extends Stage {
    constructor(scope: Construct, id: string) {
        super(scope, id, { env: ManagementAccountEnvironment });
        
        new BaseManagementStack(this, "base-mgmt");
        new BillingExportStack(this, "billing-export", { ... });
        new BillingRoleStack(this, "billing-role", { ... });
        new PolicyStack(this, "policy-baseline", { ... });
    }
}
```

**What this does:**
- Creates 4 stacks in the Management account (111122223333)
- All stacks deployed to same account/region (defined in ManagementAccountEnvironment)
- Keeps related infrastructure together

---

## 4. How TECore Code is Organized

### File Structure

```
my-cdk-project/
├── src/
│   ├── main.ts                      ← Entry point (START HERE!)
│   ├── common/
│   │   ├── index.ts                 ← Exports common stacks/constructs
│   │   ├── stacks/
│   │   │   ├── index.ts             ← Exports all stacks
│   │   │   ├── base-stack.ts        ← Parent class for all stacks
│   │   │   ├── policy-stack.ts      ← Policy creation
│   │   │   └── ...
│   │   └── constructs/
│   │       └── ...
│   ├── management-account/
│   │   ├── index.ts                 ← Management Stage
│   │   └── stacks/
│   │       └── ...
│   ├── network-account/
│   │   ├── index.ts                 ← Network Stage
│   │   └── stacks/
│   │       └── ...
│   └── ...
└── .github/
    └── workflows/
        └── cdk-deploy-pipeline.yml  ← GitHub Actions workflow
```

---

### The Flow: How Files Connect

```
┌──────────────────────────────────────────────────────────────┐
│ 1. main.ts (Application Entry Point)                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ import { ManagementAccount } from "./management-account";   │
│ import { NetworkAccount } from "./network-account";         │
│                                                              │
│ const app = new App();                                       │
│                                                              │
│ const mgmt = new ManagementAccount(app, "Management");      │
│ const network = new NetworkAccount(app, "Network");         │
│                                                              │
│ app.synth();  ← Generates CloudFormation                     │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 │ imports from
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ 2. management-account/index.ts (Stage Definition)           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ import { PolicyStack } from "../common/stacks";             │
│                                                              │
│ export class ManagementAccount extends Stage {              │
│     constructor(scope, id) {                                 │
│         new PolicyStack(this, "policy-baseline", {...});    │
│     }                                                        │
│ }                                                            │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 │ imports from
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ 3. common/stacks/index.ts (Barrel Export)                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ export * from './policy-stack';                             │
│ export * from './base-stack';                               │
│ // ... exports all stacks                                   │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 │ imports from
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ 4. common/stacks/policy-stack.ts (The Actual Stack)         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ export class PolicyStack extends BaseStack {                │
│     constructor(scope, id, props) {                          │
│         // Create AWS Organizations policies                 │
│         new organizations.CfnPolicy(this, 'Policy', {...});  │
│     }                                                        │
│ }                                                            │
└──────────────────────────────────────────────────────────────┘
```

---

### What is index.ts?

**index.ts** is a "barrel file" - it exports everything from a directory.

**Why?** So you can import like this:
```typescript
import { ScpBaselineStack, BaseStack } from "../common/stacks";
```

Instead of:
```typescript
import { ScpBaselineStack } from "../common/stacks/scp-baseline-stack";
import { BaseStack } from "../common/stacks/base-stack";
```

**Example from common/stacks/index.ts:**
```typescript
export * from './base-stack';
export * from './policy-stack';
export * from './network-stack';
// ... etc
```

**What `export *` means:**
- Export everything from these files
- Makes them available to anyone who imports from this directory

---

## 5. Reading a Stack File

Let's walk through a **Policy Management Stack** line by line.

### Full Example: policy-stack.ts

```typescript
// 1. IMPORTS - Bringing in code we need
import { StackProps } from "aws-cdk-lib";
import { Construct } from "constructs";
import * as organizations from "aws-cdk-lib/aws-organizations";
import { NagSuppressions } from "cdk-nag";
import * as fs from "fs";
import * as path from "path";
import { BaseStack } from "./base-stack";

// 2. INTERFACE - Define configuration options
export interface PolicyStackProps extends StackProps {
    organizationId?: string;
    organizationName?: "Production" | "Development" | "Staging";
    environment?: "Commercial" | "GovCloud";
    rootOuId?: string;
    testPolicyNames?: string[];
}

// 3. CLASS - The Stack blueprint
export class PolicyStack extends BaseStack {
    // 4. PUBLIC PROPERTY - Data other code can access
    public readonly policies: Map<string, organizations.CfnPolicy> = new Map();

    // 5. CONSTRUCTOR - Setup function that runs when creating the stack
    constructor(scope: Construct, id: string, props: PolicyStackProps = {}) {
        // 6. Call parent constructor
        super(scope, id, props);

        // 7. NAG SUPPRESSIONS (explained later)
        NagSuppressions.addStackSuppressions(this, [
            {
                id: "AwsSolutions-IAM5",
                reason: "Organizations APIs require wildcard permissions",
            },
        ]);

        // 8. GET CONFIGURATION
        const orgName = props.organizationName || "Production";
        const env = props.environment || "Commercial";

        // 9. BUILD FILE PATH
        const policiesDir = path.join(process.cwd(), "policies", orgName, env);

        // 10. CHECK IF DIRECTORY EXISTS
        if (!fs.existsSync(policiesDir)) {
            throw new Error(`Policy directory not found: ${policiesDir}`);
        }

        // 11. READ POLICY FILES
        const allPolicyFiles = fs.readdirSync(policiesDir).filter(f => f.endsWith('.json'));

        // 12. LOOP THROUGH FILES AND CREATE POLICIES
        for (const file of allPolicyFiles) {
            const filePath = path.join(policiesDir, file);
            const policyContent = fs.readFileSync(filePath, 'utf-8');
            
            // 13. CREATE AWS RESOURCE (the actual policy)
            const policy = new organizations.CfnPolicy(this, file, {
                name: file.replace('.json', ''),
                type: 'SERVICE_CONTROL_POLICY',
                content: policyContent,
            });
            
            // 14. STORE IN MAP FOR LATER USE
            this.policies.set(file.replace('.json', ''), policy);
        }
    }
}
```

---

### Breaking Down Key Parts

#### **Part 1: The Interface**
```typescript
export interface PolicyStackProps extends StackProps {
    organizationName?: "Production" | "Development";
}
```

This says: "When creating this stack, you can provide these configuration options"

**Using it:**
```typescript
new PolicyStack(this, 'MyStack', {
    organizationName: 'Production',  // ← Must be one of the allowed values
});
```

---

#### **Part 2: The Constructor Parameters**
```typescript
constructor(scope: Construct, id: string, props: PolicyStackProps = {})
```

**Every CDK construct/stack takes these 3 parameters:**

1. **scope: Construct** - The parent (where this stack lives)
   - Usually `this` (the current Stage)
   - Example: `new ScpBaselineStack(this, ...)`

2. **id: string** - Unique name for this stack
   - Used in CloudFormation stack name
   - Example: `"policy-baseline"`

3. **props: Props** - Configuration options
   - Type comes from the interface you defined
   - Example: `{ organizationName: 'Production' }`

---

#### **Part 3: Creating AWS Resources**
```typescript
const policy = new organizations.CfnPolicy(this, 'MyPolicy', {
    name: 'PolicyName',
    type: 'SERVICE_CONTROL_POLICY',
    content: policyDocument,
});
```

**What each parameter means:**

1. **this** - The scope (this stack)
2. **'MyPolicy'** - Logical ID (unique within this stack)
3. **{ ... }** - Properties for the policy

**This creates:** An AWS Organizations Service Control Policy

---

## 6. GitHub Workflows Explained

### What is a GitHub Workflow?

A **GitHub Actions workflow** is automation that runs when certain events happen (like pushing code or creating a PR).

---

### TECore's Deployment Workflow

**File:** `.github/workflows/cdk-deploy-pipeline.yml`

```yaml
name: CDK Deploy Pipeline Workflow
on:
  workflow_call:
    inputs:
      runs-on:
        description: 'Runner to use for jobs'
        default: 'ubuntu-latest-large'
        type: string
      stack-prefix:
        description: 'Stack prefix to use for CDK operations'
        required: true
        type: string

jobs:
  deploy:
    runs-on: ${{ inputs.runs-on }}
    permissions:
      id-token: write
      contents: read
    env:
      STACK_PREFIX: ${{ inputs.stack-prefix }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
      - name: Install dependencies
        run: npm ci
      - name: CDK Synth
        run: npx cdk synth
      - name: CDK Deploy
        run: npx cdk deploy --ci --app "cdk.out/assembly-$STACK_PREFIX" "$STACK_PREFIX/*"
```

---

### Breaking Down the Workflow

#### **1. Workflow Name**
```yaml
name: CDK Deploy Pipeline Workflow
```
- Human-readable name that appears in GitHub UI

---

#### **2. Trigger (When Does This Run?)**
```yaml
on:
  workflow_call:
```

**What this means:**
- **workflow_call** = This workflow is called by other workflows (not triggered directly)
- Like a reusable function that other workflows can use

**Other common triggers:**
```yaml
on:
  push:
    branches: [main]     # Run when pushing to main branch
  pull_request:          # Run on pull requests
  schedule:
    - cron: '0 0 * * *'  # Run daily at midnight
```

---

#### **3. Inputs (Parameters)**
```yaml
on:
  workflow_call:
    inputs:
      stack-prefix:
        description: 'Stack prefix to use'
        required: true
        type: string
```

**What this means:**
- The calling workflow must provide `stack-prefix`
- Example: `stack-prefix: "Management"` or `stack-prefix: "Network"`
- Used to deploy only specific stacks

---

#### **4. Jobs (Work to be Done)**
```yaml
jobs:
  deploy:
    runs-on: ${{ inputs.runs-on }}
```

**What this means:**
- **jobs:** = List of things to do
- **deploy:** = Name of this job
- **runs-on:** = Which computer/server to run on
- **${{ }}** = Variable syntax (like `${variable}` in shell scripts)

---

#### **5. Permissions**
```yaml
permissions:
  id-token: write
  contents: read
```

**What this means:**
- **id-token: write** = Can create temporary AWS credentials (OIDC)
- **contents: read** = Can read the repository code
- Security feature: Only grant minimum necessary permissions

---

#### **6. Environment Variables**
```yaml
env:
  STACK_PREFIX: ${{ inputs.stack-prefix }}
  AWS_REGION: us-east-1
```

**What this means:**
- Set environment variables available to all steps
- Like setting variables in your terminal: `export STACK_PREFIX=RootPayer`

---

#### **7. Steps (Sequential Actions)**
```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v4
```

**What this means:**
- **steps:** = List of actions to perform in order
- **- name:** = Description of this step
- **uses:** = Use a pre-built action (someone else's code)
- **actions/checkout@v4** = GitHub's official action to download the repository code

**Common actions:**
- `actions/checkout` = Download code
- `actions/setup-node` = Install Node.js
- `aws-actions/configure-aws-credentials` = Set up AWS access

---

#### **8. Running Commands**
```yaml
- name: Install dependencies
  run: npm ci

- name: CDK Synth
  run: npx cdk synth

- name: CDK Deploy
  run: npx cdk deploy --ci --app "cdk.out/assembly-$STACK_PREFIX" "$STACK_PREFIX/*"
```

**What this means:**
- **run:** = Execute this command (like typing in terminal)
- Commands run sequentially (one after another)
- If any command fails, the workflow stops

**What each command does:**

1. **npm ci** = Install dependencies (like `npm install` but for CI/CD)
2. **npx cdk synth** = Convert TypeScript to CloudFormation templates
3. **npx cdk deploy** = Deploy to AWS

---

### How Workflows Trigger in TECore

```
┌──────────────────────────────────────────────────────────────┐
│ Developer Action: Push code to GitHub                       │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ Main Workflow: .github/workflows/deploy-root-payer.yml      │
│                                                              │
│ on:                                                          │
│   push:                                                      │
│     branches: [main]                                         │
│                                                              │
│ jobs:                                                        │
│   call-reusable-workflow:                                    │
│     uses: ./.github/workflows/cdk-deploy-pipeline.yml       │
│     with:                                                    │
│       stack-prefix: "RootPayer"                              │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 │ calls
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ Reusable Workflow: cdk-deploy-pipeline.yml                  │
│                                                              │
│ Receives: stack-prefix = "RootPayer"                        │
│                                                              │
│ Steps:                                                       │
│ 1. Checkout code                                             │
│ 2. Configure AWS credentials                                │
│ 3. Install dependencies (npm ci)                            │
│ 4. Generate CloudFormation (cdk synth)                      │
│ 5. Deploy to AWS (cdk deploy RootPayer/*)                   │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. How Everything Connects

### The Complete Deployment Flow

```
┌──────────────────────────────────────────────────────────────┐
│ STEP 1: Developer writes TypeScript code                    │
│                                                              │
│ File: src/management-account/stacks/my-new-stack.ts         │
│                                                              │
│ export class MyNewStack extends BaseStack {                 │
│     constructor(scope, id, props) {                          │
│         super(scope, id, props);                             │
│         new s3.Bucket(this, 'MyBucket', {...});              │
│     }                                                        │
│ }                                                            │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 2: Export from index.ts                                │
│                                                              │
│ File: src/management-account/stacks/index.ts                │
│                                                              │
│ export * from './my-new-stack';                             │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 3: Use in Stage                                        │
│                                                              │
│ File: src/management-account/index.ts                       │
│                                                              │
│ import { MyNewStack } from './stacks';                      │
│                                                              │
│ export class ManagementAccount extends Stage {              │
│     constructor(scope, id) {                                 │
│         super(scope, id, {...});                             │
│         new MyNewStack(this, 'my-new-stack');               │
│     }                                                        │
│ }                                                            │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 4: Instantiate in main.ts                              │
│                                                              │
│ File: src/main.ts                                            │
│                                                              │
│ import { ManagementAccount } from './management-account';   │
│                                                              │
│ const app = new App();                                       │
│ const mgmt = new ManagementAccount(app, 'Management');      │
│ app.synth();                                                 │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 5: Push to GitHub                                      │
│                                                              │
│ git add .                                                    │
│ git commit -m "feat: add new stack"                         │
│ git push origin main                                         │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 6: GitHub Actions triggered                            │
│                                                              │
│ Workflow: .github/workflows/deploy-management.yml           │
│                                                              │
│ Trigger: push to main branch                                │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 7: Workflow runs cdk-deploy-pipeline.yml               │
│                                                              │
│ Jobs:                                                        │
│ 1. Checkout code from GitHub                                │
│ 2. Configure AWS credentials (OIDC)                         │
│ 3. Install Node.js and dependencies                         │
│ 4. Run: npx cdk synth                                        │
│    ├─ Executes main.ts                                       │
│    ├─ Creates CloudFormation templates                      │
│    └─ Outputs to cdk.out/ directory                         │
│ 5. Run: npx cdk deploy Management/*                         │
│    ├─ Uploads templates to S3                               │
│    ├─ Creates/updates CloudFormation stacks                 │
│    └─ Provisions AWS resources                              │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│ STEP 8: AWS CloudFormation creates resources                │
│                                                              │
│ Stack: Management/my-new-stack                               │
│ Resources:                                                   │
│ - S3 Bucket (from your TypeScript code)                     │
│ - IAM Roles                                                  │
│ - Policies                                                   │
│ - etc.                                                       │
└──────────────────────────────────────────────────────────────┘
```

---

### Key Points to Remember

1. **main.ts is the entry point**
   - Everything starts here
   - Creates the CDK App
   - Instantiates all Stages

2. **Stages group Stacks**
   - One Stage per AWS account (usually)
   - Example: Management, Network, Security

3. **Stacks define AWS resources**
   - Each stack = 1 CloudFormation stack
   - Contains constructs (VPC, S3, Lambda, etc.)

4. **index.ts files are for exports**
   - "Barrel files" that re-export code
   - Simplify imports

5. **GitHub workflows automate deployment**
   - Triggered by events (push, PR, etc.)
   - Run CDK commands
   - Deploy to AWS

---

## 8. NAG Suppressions

### What is CDK NAG?

**CDK NAG** is a security scanning tool that checks your CDK code for best practices and security issues.

**NAG = "Nag"** (like someone nagging you to follow rules)

---

### Why Suppress NAG Warnings?

Sometimes NAG flags something that is:
- **Intentional** - You made a conscious decision
- **False positive** - NAG is wrong
- **Acceptable risk** - You understand the risk and accept it

**But you MUST document why!**

---

### Real Example from a Policy Stack

```typescript
NagSuppressions.addStackSuppressions(this, [
    {
        id: "AwsSolutions-IAM5",
        reason: "AWS Organizations APIs (AttachPolicy, DetachPolicy) do not support resource-level permissions. Wildcard (*) is required. Reference: AWS Organizations service authorization documentation.",
        appliesTo: ["Resource::*"],
    },
    {
        id: "NIST.800.53.R5-IAMNoInlinePolicy",
        reason: "The IAM policy is created by CDK's AwsCustomResource construct for Organizations API calls. This is a CloudFormation custom resource that only executes during stack operations.",
    },
]);
```

---

### Breaking Down a NAG Suppression

```typescript
{
    id: "AwsSolutions-IAM5",
    reason: "Organizations APIs require wildcard permissions",
    appliesTo: ["Resource::*"],
}
```

**Parts:**

1. **id** - The NAG rule being suppressed
   - Example: `AwsSolutions-IAM5` = "No wildcard IAM permissions"

2. **reason** - WHY you're suppressing it
   - Must be a valid technical reason
   - Should reference AWS documentation if possible

3. **appliesTo** - WHERE the suppression applies
   - Example: `["Resource::*"]` = Only suppress for wildcard resources
   - Narrows the suppression scope

---

### Common NAG Rules in TECore

| Rule ID | What It Checks | Common Reason to Suppress |
|---------|----------------|---------------------------|
| AwsSolutions-IAM5 | No wildcard IAM permissions | Some AWS APIs don't support resource-level permissions |
| AwsSolutions-L1 | Lambda using latest runtime | CDK-managed Lambda (can't control runtime) |
| NIST.800.53.R5-LambdaInsideVPC | Lambda must be in VPC | Lambda calls public AWS APIs (doesn't need VPC) |
| NIST.800.53.R5-LambdaDLQ | Lambda must have Dead Letter Queue | CloudFormation custom resource (failures handled by CFN) |

---

### When to Use NAG Suppressions

**✅ Good reasons:**
- AWS API limitations (some APIs require wildcards)
- CDK-generated resources you can't control
- Temporary resources (CloudFormation custom resources)
- Well-documented exceptions

**❌ Bad reasons:**
- "I don't want to deal with this"
- "It's too hard to fix"
- No explanation provided
- Security shortcuts for production resources

---

## 9. Quick Reference Guide

### TypeScript Cheat Sheet

| Syntax | Meaning | Example |
|--------|---------|---------|
| `import { X } from 'y'` | Import specific items | `import { Stack } from 'aws-cdk-lib'` |
| `import * as x from 'y'` | Import everything as namespace | `import * as s3 from 'aws-cdk-lib/aws-s3'` |
| `export class X {}` | Make class available to other files | `export class MyStack extends Stack {}` |
| `export interface X {}` | Make interface available | `export interface Props {}` |
| `export * from './file'` | Re-export everything from file | `export * from './stacks'` |
| `const x = y` | Create constant variable | `const bucket = new Bucket(...)` |
| `let x = y` | Create mutable variable | `let counter = 0` |
| `x?: type` | Optional property | `name?: string` |
| `x: type` | Required property | `name: string` |
| `x | y` | Type union (OR) | `env: "prod" | "dev"` |
| `extends` | Inherit from parent | `class MyStack extends Stack` |
| `super()` | Call parent constructor | `super(scope, id, props)` |
| `this` | Reference to current instance | `new Bucket(this, 'MyBucket')` |
| `new` | Create instance of class | `new Stack(app, 'MyStack')` |
| `//` | Single-line comment | `// This is a comment` |
| `/* */` | Multi-line comment | `/* Comment block */` |

---

### CDK Cheat Sheet

| Concept | What It Is | Example |
|---------|------------|---------|
| **App** | Root of CDK app | `const app = new App()` |
| **Stage** | Group of stacks for an account | `class RootPayer extends Stage` |
| **Stack** | Deployable unit (CloudFormation) | `class MyStack extends Stack` |
| **Construct** | Any cloud component | `new Bucket(this, 'MyBucket')` |
| **Props** | Configuration options | `interface MyStackProps extends StackProps` |
| **L1 Construct** | CloudFormation resource | `new s3.CfnBucket(...)` |
| **L2 Construct** | Nice wrapper | `new s3.Bucket(...)` |
| **L3 Construct** | Pattern/solution | `new s3deploy.BucketDeployment(...)` |
| **synth()** | Generate CloudFormation | `app.synth()` |
| **deploy** | Deploy to AWS | `cdk deploy` |

---

### GitHub Workflow Cheat Sheet

| Keyword | Meaning | Example |
|---------|---------|---------|
| `name:` | Workflow name | `name: Deploy Pipeline` |
| `on:` | Trigger events | `on: push` |
| `workflow_call:` | Reusable workflow | Called by other workflows |
| `inputs:` | Parameters | `stack-prefix: string` |
| `jobs:` | Work units | `jobs: deploy:` |
| `runs-on:` | Runner OS | `runs-on: ubuntu-latest` |
| `permissions:` | GitHub token permissions | `id-token: write` |
| `env:` | Environment variables | `AWS_REGION: us-east-1` |
| `steps:` | Sequential actions | List of commands |
| `uses:` | Pre-built action | `uses: actions/checkout@v4` |
| `run:` | Shell command | `run: npm ci` |
| `${{ }}` | Variable syntax | `${{ inputs.stack-prefix }}` |

---

### Common CDK Commands

| Command | What It Does |
|---------|--------------|
| `npm ci` | Install dependencies (CI mode) |
| `npx cdk synth` | Generate CloudFormation templates |
| `npx cdk deploy` | Deploy all stacks |
| `npx cdk deploy Management/*` | Deploy only Management account stacks |
| `npx cdk diff` | Show changes before deploying |
| `npx cdk destroy` | Delete stacks from AWS |
| `npx cdk ls` | List all stacks in app |

---

### File Naming Conventions

| Pattern | Purpose | Example |
|---------|---------|---------|
| `main.ts` | Application entry point | `src/main.ts` |
| `index.ts` | Barrel export file | `src/common/stacks/index.ts` |
| `*-stack.ts` | Stack definition | `policy-stack.ts` |
| `*-construct.ts` | Reusable construct | `secure-bucket-construct.ts` |
| `base-*.ts` | Base/parent class | `base-stack.ts` |
| `*.test.ts` | Test file | `policy-stack.test.ts` |

---

## 10. Putting It All Together: Complete Example

Let's walk through creating a new stack from scratch.

### Scenario: Create a Stack that Deploys an S3 Bucket

---

### Step 1: Create the Stack File

**File:** `src/management-account/stacks/my-bucket-stack.ts`

```typescript
// 1. Import what we need
import { StackProps } from "aws-cdk-lib";
import { Construct } from "constructs";
import * as s3 from "aws-cdk-lib/aws-s3";
import { BaseStack } from "../../common/stacks/base-stack";
import { RemovalPolicy } from "aws-cdk-lib";

// 2. Define configuration interface
export interface MyBucketStackProps extends StackProps {
    /**
     * Name for the S3 bucket
     * @example "my-company-bucket"
     */
    bucketName?: string;
    
    /**
     * Enable versioning?
     * @default true
     */
    versioned?: boolean;
}

// 3. Create the Stack class
export class MyBucketStack extends BaseStack {
    /**
     * The S3 bucket created by this stack
     * Public so other code can reference it
     */
    public readonly bucket: s3.Bucket;

    constructor(scope: Construct, id: string, props: MyBucketStackProps = {}) {
        // 4. Call parent constructor
        super(scope, id, props);

        // 5. Get configuration with defaults
        const bucketName = props.bucketName || 'my-default-bucket';
        const versioned = props.versioned ?? true;  // ?? = "if undefined, use true"

        // 6. Create the S3 bucket
        this.bucket = new s3.Bucket(this, 'MyBucket', {
            bucketName: bucketName,
            versioned: versioned,
            encryption: s3.BucketEncryption.S3_MANAGED,
            blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
            removalPolicy: RemovalPolicy.RETAIN,  // Keep bucket if stack deleted
        });

        // 7. Add tags
        this.bucket.node.addMetadata('Purpose', 'Example bucket for guide');
    }
}
```

---

### Step 2: Export from index.ts

**File:** `src/management-account/stacks/index.ts`

```typescript
export * from './base-management-stack';
export * from './billing-role-stack';
export * from './billing-export-stack';
export * from './my-bucket-stack';  // ← Add this line
```

---

### Step 3: Use in Stage

**File:** `src/management-account/index.ts`

```typescript
import { Stage } from "aws-cdk-lib";
import { Construct } from "constructs";
import { ManagementAccountEnvironment } from "../environment-config";
import { 
    BaseManagementStack,
    MyBucketStack,  // ← Import our new stack
} from "./stacks";

export class ManagementAccount extends Stage {
    constructor(scope: Construct, id: string) {
        super(scope, id, { env: ManagementAccountEnvironment });
        
        new BaseManagementStack(this, "base-mgmt");
        
        // ← Add our new stack
        new MyBucketStack(this, "my-bucket", {
            bucketName: "example-company-bucket-12345",
            versioned: true,
        });
    }
}
```

---

### Step 4: Already Done!

**File:** `src/main.ts`

```typescript
// This file already instantiates ManagementAccount
const app = new App();
const mgmt = new ManagementAccount(app, "Management");
app.synth();
```

**No changes needed!** Because we added the stack to the ManagementAccount Stage, it's automatically included when ManagementAccount is instantiated.

---

### Step 5: Test Locally

```bash
# Generate CloudFormation template
npx cdk synth Management/my-bucket

# See what will change
npx cdk diff Management/my-bucket

# Deploy (if you have AWS access)
npx cdk deploy Management/my-bucket
```

---

### Step 6: Push to GitHub

```bash
git add .
git commit -m "feat: add S3 bucket stack"
git push origin main
```

**GitHub Actions will:**
1. Detect changes to management-account code
2. Run the deploy workflow
3. Deploy your new stack to AWS
4. Create the S3 bucket

---

### What Gets Created

**In AWS:**
- CloudFormation Stack: `Management-my-bucket`
- S3 Bucket: `example-company-bucket-12345`
  - Versioning: Enabled
  - Encryption: S3-managed
  - Public access: Blocked
  - Retention: Kept if stack deleted

---

## Summary: The Big Picture

### What You Learned

1. **TypeScript Basics**
   - How to read imports, exports, interfaces, classes
   - What const, let, constructors, and types mean

2. **AWS CDK**
   - Stacks deploy AWS resources
   - Stages group stacks for accounts
   - Props configure stacks
   - Constructs are cloud components

3. **File Organization**
   - main.ts is the entry point
   - index.ts files export code
   - Stages contain stacks
   - Stacks contain constructs

4. **GitHub Workflows**
   - Triggered by events (push, PR, etc.)
   - Run sequential steps
   - Deploy CDK to AWS

5. **How It All Connects**
   - Write TypeScript → Export in index.ts → Use in Stage → Instantiate in main.ts → Push to GitHub → Workflow deploys

---

### The Complete Flow in One Diagram

```
Developer writes code
         ↓
src/my-stack.ts (Stack definition)
         ↓
src/stacks/index.ts (Export)
         ↓
src/management-account/index.ts (Use in Stage)
         ↓
src/main.ts (Instantiate Stage)
         ↓
git push (Trigger GitHub)
         ↓
GitHub Actions Workflow
    ├─ Checkout code
    ├─ Install dependencies
    ├─ npx cdk synth (Generate CloudFormation)
    └─ npx cdk deploy (Deploy to AWS)
         ↓
AWS CloudFormation creates resources
         ↓
Infrastructure running in AWS! 🎉
```

---

### Next Steps

1. **Read existing stacks** in your CDK project
   - Start with simpler ones like base stacks
   - Work up to complex ones with multiple resources

2. **Experiment locally**
   - Run `npx cdk synth` to see CloudFormation
   - Run `npx cdk diff` to see changes
   - Read the generated CloudFormation in `cdk.out/`

3. **Make small changes**
   - Add a tag to a resource
   - Change a property
   - See how it affects the generated CloudFormation

4. **Understand the workflows**
   - Read the workflow files in `.github/workflows/`
   - See which events trigger which workflows
   - Understand the deployment pipeline

---

### Key Takeaways

1. **TypeScript is just code that describes infrastructure**
   - Not scary once you learn the syntax
   - Types help catch mistakes early

2. **CDK converts code to CloudFormation**
   - You write TypeScript
   - CDK generates JSON/YAML
   - CloudFormation creates AWS resources

3. **Everything connects through imports/exports**
   - Follow the import statements to understand dependencies
   - index.ts files simplify imports

4. **GitHub workflows automate deployment**
   - Triggered by events
   - Run CDK commands
   - Deploy to AWS automatically

5. **NAG keeps you secure**
   - Scans for security issues
   - Suppress only with good reason
   - Always document suppressions

---

**You're now ready to read and understand TypeScript CDK code!** 🚀

**Questions?** Review this guide, look at real examples in your CDK project, and experiment with `cdk synth` and `cdk diff` commands.

---

**End of Guide** (10 pages)