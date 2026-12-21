# CDK Technical Guide - Auth Server

This directory contains the AWS CDK (Cloud Development Kit) code for deploying the Authentication Server infrastructure (Keycloak). This is the comprehensive technical reference for deployment, configuration, and development.

## Overview

The Auth Server uses AWS CDK to define and deploy all required infrastructure for running a Keycloak authentication server. The infrastructure is organized into two separate stacks following OSML repository patterns:

- **NetworkStack** (`${projectName}-Network`): VPC and networking infrastructure
- **AuthServerStack** (`${projectName}-Dataplane`): Application resources including database, ECS service, and Lambda

### Infrastructure Components

- Amazon VPC with public and private subnets (or import existing VPC)
- Aurora MySQL RDS database
- ECS Fargate containers running Keycloak
- Application Load Balancer
- Lambda function for automating Keycloak configuration
- Secrets Manager secrets for credential management
- Route 53 records for custom domains (optional)
- VPC Flow Logs (retention varies by environment)

## Project Structure

```
cdk/
├── bin/                          # CDK app entry point
│   ├── app.ts                    # Main CDK application
│   └── deployment/               # Deployment configuration
│       ├── deployment.json       # Your deployment config (create from example)
│       ├── deployment.json.example
│       └── load-deployment.ts    # Configuration loader with validation
├── lib/                          # Core CDK constructs and stacks
│   ├── auth-server-stack.ts      # AuthServerStack (Dataplane)
│   ├── network-stack.ts          # NetworkStack
│   ├── constructs/               # Custom CDK constructs
│   │   ├── auth-server/          # Auth server specific constructs
│   │   │   ├── cache-ispn-jdbc-ping.xml # Infinispan cache config
│   │   │   ├── database.ts       # Aurora MySQL database
│   │   │   ├── dataplane.ts      # Dataplane construct
│   │   │   ├── ecs-roles.ts      # ECS IAM roles
│   │   │   ├── keycloak-config.ts # Keycloak configuration Lambda
│   │   │   ├── keycloak-service.ts # ECS Fargate service
│   │   │   ├── lambda-roles.ts   # Lambda IAM roles
│   │   │   └── network.ts        # Network construct
│   │   └── types.ts              # Shared types (OSMLAccount, BaseConfig)
│   └── utils/                    # Utility functions
│       └── keycloak-config-loader.ts # Keycloak auth config loader
├── lambda/                       # Lambda function code
│   └── keycloak-config/          # Keycloak configuration Lambda (TypeScript)
│       ├── index.ts              # Main Lambda handler
│       ├── src/                  # Source modules
│       │   ├── types.ts          # Runtime type definitions
│       │   ├── config.ts         # Environment variable parsing
│       │   ├── config-validation.ts # Post-deployment validation
│       │   ├── aws-utils.ts      # AWS SDK utilities
│       │   ├── health-check.ts   # Keycloak health monitoring
│       │   ├── keycloak-api.ts   # Keycloak Admin REST API client
│       │   └── utils.ts          # Retry logic and error handling
│       ├── test/                 # Lambda unit tests
│       ├── package.json          # Lambda dependencies
│       └── tsconfig.json         # TypeScript compiler config
├── scripts/                      # Utility scripts
│   └── run-integration-tests.sh  # Pre-flight wrapper for integration tests
├── test/                         # Jest tests
│   ├── *.test.ts                 # CDK construct and stack tests
│   └── integration/              # Integration tests (requires deployed stack)
│       ├── helpers.ts            # AWS + Keycloak helper functions
│       └── auth-server.integration.test.ts
├── cdk.json                      # CDK configuration
└── package.json                  # Node.js dependencies
```

## Getting Started

### Prerequisites

- **Node.js** LTS recommended
- **TypeScript**
- **AWS CLI** configured with appropriate credentials
- **AWS CDK**
- **Docker** required for building the Keycloak container image (not needed if using `KEYCLOAK_WRAPPER_IMAGE`)

### Quick Start

1. Install dependencies:

```bash
cd cdk
npm install
```

2. Create your deployment configuration:

```bash
cp bin/deployment/deployment.json.example bin/deployment/deployment.json
```

3. Update `deployment.json` with your environment settings (see [Configuration](#configuration) below).

4. Bootstrap CDK (first-time only per account/region):

```bash
cdk bootstrap aws://ACCOUNT_ID/REGION
```

Use the same `account.id` and `account.region` from your `deployment.json`. Skip this if the account/region is already bootstrapped.

5. Deploy the stacks:

```bash
npm run build
cdk synth
cdk deploy --all
```

## Configuration

All configuration is managed through a single file: `bin/deployment/deployment.json`. This includes infrastructure settings, account configuration, and optional Keycloak realm/client/user setup.

### Complete Configuration Example

```json
{
  "projectName": "MyAuthServer",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": false,
    "isAdc": false
  },
  "networkConfig": {
    "VPC_NAME": "auth-server-vpc",
    "MAX_AZS": 2,
    "SECURITY_GROUP_NAME": "auth-server-security-group"
  },
  "dataplaneConfig": {
    "KEYCLOAK_VERSION": "latest",
    "KEYCLOAK_ADMIN_USERNAME": "keycloak",
    "ECS_TASK_CPU": 4096,
    "ECS_TASK_MEMORY": 8192,
    "ECS_MIN_CONTAINERS": 2,
    "ECS_MAX_CONTAINERS": 10,
    "ECS_CPU_UTILIZATION_TARGET": 75,
    "JAVA_OPTS": "-server -Xms1024m -Xmx1638m",
    "DATABASE_INSTANCE_TYPE": "r5.large",
    "DOMAIN_INTERNET_FACING": true,
    "DOMAIN_HOSTED_ZONE_ID": "Z0123456789ABCDEFGHIJ",
    "DOMAIN_HOSTED_ZONE_NAME": "example.com",
    "KEYCLOAK_AUTH_CONFIG": {
      "realm": "my-realm",
      "enabled": true,
      "displayName": "My Authentication Realm",
      "clients": [
        {
          "clientId": "my-web-app",
          "name": "My Web Application",
          "websiteUri": "https://app.example.com",
          "publicClient": true,
          "authorizationServicesEnabled": false,
          "redirectUris": ["__PLACEHOLDER_REDIRECT_URI__"],
          "postLogoutRedirectUris": ["__PLACEHOLDER_REDIRECT_URI__"],
          "webOrigins": ["__PLACEHOLDER_WEB_ORIGIN__"]
        }
      ],
      "users": [
        {
          "username": "service-account",
          "generatePassword": true,
          "email": "service@example.com"
        }
      ],
      "roles": {
        "realm": [
          {
            "name": "admin",
            "description": "Administrator role"
          }
        ]
      }
    }
  }
}
```

**Note:** In this example, both `DOMAIN_CERTIFICATE_ARN` and `DOMAIN_HOSTNAME` are omitted. When `DOMAIN_HOSTED_ZONE_ID` and `DOMAIN_HOSTED_ZONE_NAME` are provided:

- The hostname defaults to `auth.{DOMAIN_HOSTED_ZONE_NAME}` (e.g., `auth.example.com`)
- An ACM certificate is automatically created with DNS validation
- ACM handles automatic certificate renewal

### Configuration Parameters

**Required Fields:**

| Field            | Description                                             | Validation                                  |
| ---------------- | ------------------------------------------------------- | ------------------------------------------- |
| `projectName`    | Project name used for stack naming and resource tagging | Non-empty string                            |
| `account.id`     | AWS Account ID                                          | Exactly 12 digits                           |
| `account.region` | AWS Region for deployment                               | Valid AWS region format (e.g., `us-west-2`) |

**Account Configuration:**

| Field              | Type    | Default | Description                                                                |
| ------------------ | ------- | ------- | -------------------------------------------------------------------------- |
| `account.prodLike` | boolean | `false` | Enables production settings (termination protection, longer log retention) |
| `account.isAdc`    | boolean | `false` | Indicates ADC (Air-gapped Data Center) environment                         |

**Network Configuration (`networkConfig`):**

| Field                 | Type     | Default                        | Description                                     |
| --------------------- | -------- | ------------------------------ | ----------------------------------------------- |
| `VPC_NAME`            | string   | `"auth-server-vpc"`            | Name for new VPC                                |
| `VPC_ID`              | string   | -                              | Import existing VPC (requires `TARGET_SUBNETS`) |
| `MAX_AZS`             | number   | `2`                            | Maximum Availability Zones                      |
| `TARGET_SUBNETS`      | string[] | -                              | Specific subnet IDs (required with `VPC_ID`)    |
| `SECURITY_GROUP_ID`   | string   | -                              | Import existing security group                  |
| `SECURITY_GROUP_NAME` | string   | `"auth-server-security-group"` | Name for new security group                     |

**Dataplane Configuration (`dataplaneConfig`):**

| Field                             | Type    | Default                                                | Description                                                                                                                                                                                                                                                     |
| --------------------------------- | ------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `KEYCLOAK_VERSION`                | string  | `"latest"`                                             | Keycloak version (e.g. `"26.0.7"` or `"latest"`)                                                                                                                                                                                                                |
| `KEYCLOAK_WRAPPER_IMAGE`          | string  | -                                                      | Pre-built image URI; when set, skips Docker build and pulls from registry                                                                                                                                                                                       |
| `KEYCLOAK_WRAPPER_REPOSITORY_ARN` | string  | `arn:aws:ecr:us-east-1:11111111111:repository/example` | Optional cross-account repository for image access                                                                                                                                                                                                              |
| `KEYCLOAK_ADMIN_USERNAME`         | string  | `"keycloak"`                                           | Admin username                                                                                                                                                                                                                                                  |
| `ECS_TASK_CPU`                    | number  | `4096`                                                 | CPU units (1024 = 1 vCPU)                                                                                                                                                                                                                                       |
| `ECS_TASK_MEMORY`                 | number  | `8192`                                                 | Memory in MB                                                                                                                                                                                                                                                    |
| `ECS_MIN_CONTAINERS`              | number  | `2`                                                    | Minimum container count                                                                                                                                                                                                                                         |
| `ECS_MAX_CONTAINERS`              | number  | `10`                                                   | Maximum container count                                                                                                                                                                                                                                         |
| `ECS_CPU_UTILIZATION_TARGET`      | number  | `75`                                                   | Auto-scaling CPU target (%)                                                                                                                                                                                                                                     |
| `JAVA_OPTS`                       | string  | `"-server -Xms1024m -Xmx1638m"`                        | JVM options                                                                                                                                                                                                                                                     |
| `DATABASE_INSTANCE_TYPE`          | string  | `"r5.large"`                                           | RDS instance type                                                                                                                                                                                                                                               |
| `DATABASE_ENGINE_VERSION`         | string  | `"8.0"`                                                | Aurora MySQL engine version. A major version (`"8.0"`) uses the region's default minor at cluster creation; a full version (e.g. `"8.0.mysql_aurora.3.10.3"`) pins it. List available versions with `aws rds describe-db-engine-versions --engine aurora-mysql` |
| `DATABASE_PORT`                   | number  | `3306`                                                 | RDS database port (non-default recommended for NAG RDS11 compliance)                                                                                                                                                                                            |
| `BACKTRACK_WINDOW_SECONDS`        | number  | -                                                      | Aurora MySQL backtrack window in seconds (max 259200, omit to disable)                                                                                                                                                                                          |
| `DOMAIN_HOSTNAME`                 | string  | -                                                      | Custom domain hostname (defaults to `auth.{DOMAIN_HOSTED_ZONE_NAME}` if not provided)                                                                                                                                                                           |
| `DOMAIN_INTERNET_FACING`          | boolean | `true`                                                 | Internet-facing load balancer                                                                                                                                                                                                                                   |
| `DOMAIN_CERTIFICATE_ARN`          | string  | -                                                      | ACM certificate ARN (optional if `DOMAIN_HOSTED_ZONE_ID` provided)                                                                                                                                                                                              |
| `DOMAIN_HOSTED_ZONE_ID`           | string  | -                                                      | Route53 hosted zone ID for DNS records and auto-certificate creation                                                                                                                                                                                            |
| `DOMAIN_HOSTED_ZONE_NAME`         | string  | -                                                      | Route53 hosted zone name (required with `DOMAIN_HOSTED_ZONE_ID`)                                                                                                                                                                                                |
| `KEYCLOAK_AUTH_CONFIG`            | object  | -                                                      | Keycloak realm configuration                                                                                                                                                                                                                                    |

**Keycloak Auth Configuration (`dataplaneConfig.KEYCLOAK_AUTH_CONFIG`):**

This optional section configures Keycloak realms, clients, and users. When provided, a Lambda function is created to automatically configure Keycloak on deployment.

**Config Lambda customization (`DataplaneProps`):**

The configuration Lambda can be adapted to restricted environments through three optional `Dataplane` construct props. Defaults are unchanged when the props are omitted.

| Prop                      | Type              | Description                                                                                                                                      |
| ------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `configLambdaLayers`      | `ILayerVersion[]` | Lambda layers to attach, e.g. a private certificate authority bundle                                                                             |
| `configLambdaEnvironment` | `object`          | Additional environment variables, e.g. `NODE_EXTRA_CA_CERTS=/opt/ca-bundle.pem` to trust a private CA. Construct-owned variables take precedence |
| `configLambdaRuntime`     | `Runtime`         | Runtime override for regions/partitions where the default (`NODEJS_24_X`) is not yet available                                                   |

```ts
new Dataplane(this, 'Dataplane', {
  // ...
  configLambdaLayers: [caBundleLayer],
  configLambdaEnvironment: { NODE_EXTRA_CA_CERTS: '/opt/ca-bundle.pem' },
  configLambdaRuntime: Runtime.NODEJS_20_X,
});
```

| Field         | Type    | Description                       |
| ------------- | ------- | --------------------------------- |
| `realm`       | string  | Realm name                        |
| `enabled`     | boolean | Whether the realm is enabled      |
| `displayName` | string  | Display name for the realm        |
| `clients`     | array   | Array of client configurations    |
| `users`       | array   | Array of user configurations      |
| `roles`       | object  | Realm role definitions (optional) |

**Client Configuration Fields:**

| Field                          | Type     | Required | Description                                                                 |
| ------------------------------ | -------- | -------- | --------------------------------------------------------------------------- |
| `clientId`                     | string   | Yes      | Unique client identifier                                                    |
| `name`                         | string   | No       | Display name                                                                |
| `description`                  | string   | No       | Client description                                                          |
| `publicClient`                 | boolean  | Yes      | Public client (no client secret)                                            |
| `authorizationServicesEnabled` | boolean  | Yes      | Enable fine-grained authorization                                           |
| `standardFlowEnabled`          | boolean  | No       | Enable Authorization Code flow                                              |
| `directAccessGrantsEnabled`    | boolean  | No       | Enable Resource Owner Password Credentials grant                            |
| `implicitFlowEnabled`          | boolean  | No       | Enable Implicit flow                                                        |
| `serviceAccountsEnabled`       | boolean  | No       | Enable Client Credentials grant                                             |
| `websiteUri`                   | string   | No       | Base URI used for placeholder replacement                                   |
| `redirectUris`                 | string[] | No       | Allowed redirect URIs (supports `__PLACEHOLDER_REDIRECT_URI__`)             |
| `postLogoutRedirectUris`       | string[] | No       | Allowed post-logout redirect URIs (supports `__PLACEHOLDER_REDIRECT_URI__`) |
| `webOrigins`                   | string[] | No       | Allowed CORS origins (supports `__PLACEHOLDER_WEB_ORIGIN__`)                |

**User Configuration Fields:**

| Field              | Type    | Required | Description                                                        |
| ------------------ | ------- | -------- | ------------------------------------------------------------------ |
| `username`         | string  | Yes      | Keycloak username                                                  |
| `generatePassword` | boolean | Yes      | Auto-generate password stored in Secrets Manager                   |
| `ssmPasswordPath`  | string  | No       | Custom Secrets Manager path (default: `users/{username}/password`) |
| `email`            | string  | No       | User email address                                                 |
| `firstName`        | string  | No       | User first name                                                    |
| `lastName`         | string  | No       | User last name                                                     |
| `enabled`          | boolean | No       | Whether the user is enabled                                        |

**Role Configuration:**

The `roles` object contains realm-level role definitions:

| Field                       | Type   | Required | Description                 |
| --------------------------- | ------ | -------- | --------------------------- |
| `roles.realm`               | array  | No       | Array of realm role objects |
| `roles.realm[].name`        | string | Yes      | Role name                   |
| `roles.realm[].description` | string | No       | Role description            |

**Placeholder Replacement in Auth Config:**

- `__PLACEHOLDER_REDIRECT_URI__` → `${websiteUri}/*`
- `__PLACEHOLDER_WEB_ORIGIN__` → `${websiteUri}`

### Common Deployment Scenarios

#### Scenario 1: New VPC (Default)

Create a new VPC with default settings:

```json
{
  "projectName": "MyAuthServer",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": false,
    "isAdc": false
  }
}
```

This creates:

- New VPC named `auth-server-vpc` with 2 AZs
- Public and private subnets with NAT Gateway
- New security group
- VPC Flow Logs with 1-month retention

#### Scenario 2: Existing VPC

Use an existing VPC with specific subnets:

```json
{
  "projectName": "MyAuthServer",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": false,
    "isAdc": false
  },
  "networkConfig": {
    "VPC_ID": "vpc-0123456789abcdef0",
    "TARGET_SUBNETS": ["subnet-11111111", "subnet-22222222"],
    "SECURITY_GROUP_ID": "sg-0123456789abcdef0"
  }
}
```

**Note:** When using `VPC_ID`, you must also provide `TARGET_SUBNETS`.

#### Scenario 3: Production Environment

Production deployment with enhanced security:

```json
{
  "projectName": "ProdAuthServer",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": true,
    "isAdc": false
  },
  "dataplaneConfig": {
    "KEYCLOAK_VERSION": "26.0.7",
    "ECS_MIN_CONTAINERS": 3,
    "ECS_MAX_CONTAINERS": 20,
    "DATABASE_INSTANCE_TYPE": "r5.xlarge",
    "DOMAIN_HOSTNAME": "auth.example.com",
    "DOMAIN_INTERNET_FACING": true,
    "DOMAIN_CERTIFICATE_ARN": "arn:aws:acm:...",
    "DOMAIN_HOSTED_ZONE_ID": "Z...",
    "DOMAIN_HOSTED_ZONE_NAME": "example.com"
  }
}
```

Production settings enable:

- Stack termination protection
- Database deletion protection
- VPC Flow Logs with 1-month retention (log group retained on stack deletion)

#### Scenario 4: Internal-Only Deployment

Internal load balancer without public DNS:

```json
{
  "projectName": "InternalAuth",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": false,
    "isAdc": false
  },
  "dataplaneConfig": {
    "DOMAIN_INTERNET_FACING": false
  }
}
```

**Note:** When `DOMAIN_INTERNET_FACING` is `false`, `DOMAIN_HOSTNAME` is optional (will use ALB DNS) and TLS is not required.

#### Scenario 5: Public Deployment with Auto-Created Certificate

For public-facing deployments, TLS is required. You can either provide an existing certificate ARN or let CDK create one automatically using DNS validation:

```json
{
  "projectName": "PublicAuth",
  "account": {
    "id": "123456789012",
    "region": "us-west-2",
    "prodLike": false,
    "isAdc": false
  },
  "dataplaneConfig": {
    "DOMAIN_INTERNET_FACING": true,
    "DOMAIN_HOSTED_ZONE_ID": "Z0123456789ABCDEFGHIJ",
    "DOMAIN_HOSTED_ZONE_NAME": "example.com"
  }
}
```

When `DOMAIN_HOSTED_ZONE_ID` and `DOMAIN_HOSTED_ZONE_NAME` are provided without `DOMAIN_CERTIFICATE_ARN`:

- The hostname defaults to `auth.{DOMAIN_HOSTED_ZONE_NAME}` (e.g., `auth.example.com`)
- An ACM certificate is automatically created with DNS validation
- The certificate is validated using Route53 DNS records (created automatically)
- ACM handles automatic certificate renewal (no manual intervention needed)
- In production (`prodLike: true`), the certificate is retained on stack deletion
- In non-production, the certificate is deleted with the stack

**Note:** If you prefer to manage certificates separately, provide `DOMAIN_CERTIFICATE_ARN` instead. You can also override the default hostname by providing `DOMAIN_HOSTNAME`.

### Stack Naming Convention

Stacks are named using the pattern `${projectName}-<StackType>`:

| Stack     | Name Pattern               | Example                  |
| --------- | -------------------------- | ------------------------ |
| Network   | `${projectName}-Network`   | `MyAuthServer-Network`   |
| Dataplane | `${projectName}-Dataplane` | `MyAuthServer-Dataplane` |

## Troubleshooting

### Common Errors

#### Missing deployment.json

```
DeploymentConfigError: Missing deployment.json file at /path/to/bin/deployment/deployment.json.
Please create it by copying deployment.json.example
```

**Solution:** Copy the example file:

```bash
cp bin/deployment/deployment.json.example bin/deployment/deployment.json
```

#### Invalid AWS Account ID

```
DeploymentConfigError: Invalid AWS account ID format: 'abc123'. Must be exactly 12 digits.
```

**Solution:** Ensure `account.id` is exactly 12 digits (e.g., `"123456789012"`).

#### Invalid AWS Region

```
DeploymentConfigError: Invalid AWS region format: 'invalid'. Must follow pattern like 'us-east-1'.
```

**Solution:** Use a valid AWS region format (e.g., `us-west-2`, `eu-west-1`).

#### Invalid VPC ID Format

```
DeploymentConfigError: Invalid VPC ID format: 'my-vpc'. Must start with 'vpc-' followed by 8 or 17 hexadecimal characters.
```

**Solution:** Use the correct VPC ID format (e.g., `vpc-0123456789abcdef0`).

#### Missing TARGET_SUBNETS with VPC_ID

```
DeploymentConfigError: When VPC_ID is provided, TARGET_SUBNETS must also be specified with at least one subnet ID
```

**Solution:** Add `TARGET_SUBNETS` array when using an existing VPC:

```json
{
  "networkConfig": {
    "VPC_ID": "vpc-...",
    "TARGET_SUBNETS": ["subnet-...", "subnet-..."]
  }
}
```

#### Invalid Security Group ID

```
DeploymentConfigError: Invalid security group ID format: 'my-sg'. Must start with 'sg-' followed by 8 or 17 hexadecimal characters.
```

**Solution:** Use the correct security group ID format (e.g., `sg-0123456789abcdef0`).

#### DOMAIN_HOSTNAME Required for Internet-Facing

```
Error: DOMAIN_HOSTNAME or DOMAIN_HOSTED_ZONE_NAME is required when DOMAIN_INTERNET_FACING is true (public-facing deployment)
```

**Solution:** Either provide a `DOMAIN_HOSTNAME`, `DOMAIN_HOSTED_ZONE_NAME` (hostname defaults to `auth.{zoneName}`), or set `DOMAIN_INTERNET_FACING` to `false`:

```json
{
  "dataplaneConfig": {
    "DOMAIN_INTERNET_FACING": false
  }
}
```

#### DOMAIN_HOSTED_ZONE_NAME Required with DOMAIN_HOSTED_ZONE_ID

```
Error: DOMAIN_HOSTED_ZONE_NAME is required when DOMAIN_HOSTED_ZONE_ID is provided.
```

**Solution:** When using `DOMAIN_HOSTED_ZONE_ID`, you must also provide `DOMAIN_HOSTED_ZONE_NAME`:

```json
{
  "dataplaneConfig": {
    "DOMAIN_HOSTED_ZONE_ID": "Z0123456789ABCDEFGHIJ",
    "DOMAIN_HOSTED_ZONE_NAME": "example.com"
  }
}
```

#### TLS Required for Public-Facing Deployments

```
Error: TLS is required for public-facing deployments. Provide either DOMAIN_CERTIFICATE_ARN or DOMAIN_HOSTED_ZONE_ID (to auto-create an ACM certificate with DNS validation).
```

**Solution:** For internet-facing deployments, you must configure TLS. Either:

1. Provide an existing certificate:

```json
{
  "dataplaneConfig": {
    "DOMAIN_HOSTNAME": "auth.example.com",
    "DOMAIN_INTERNET_FACING": true,
    "DOMAIN_CERTIFICATE_ARN": "arn:aws:acm:us-west-2:123456789012:certificate/..."
  }
}
```

2. Or let CDK create one automatically (recommended):

```json
{
  "dataplaneConfig": {
    "DOMAIN_INTERNET_FACING": true,
    "DOMAIN_HOSTED_ZONE_ID": "Z0123456789ABCDEFGHIJ",
    "DOMAIN_HOSTED_ZONE_NAME": "example.com"
  }
}
```

**Note:** HTTP-only is allowed for internal deployments (`DOMAIN_INTERNET_FACING: false`).

### Deployment Issues

#### VPC Not Found During Import

If CDK fails to find your VPC during synthesis:

1. Verify the VPC ID is correct
2. Ensure you're deploying to the correct region
3. Check that your AWS credentials have permission to describe VPCs

#### Stack Dependency Errors

The AuthServerStack depends on NetworkStack. If you see dependency errors:

1. Ensure both stacks are being deployed
2. Check that the Network stack completes before Dataplane

## Development

### Available Scripts

```bash
# Build TypeScript
npm run build

# Run unit/CDK tests (default — does not include integration tests)
npm test

# Run integration tests (requires deployed stack + AWS credentials)
npm run test:integration

# Run all tests (unit + integration)
npm run test:all

# Watch mode for development
npm run watch

# Run any CDK command
cdk synth
cdk deploy --all
cdk diff
cdk destroy
```

#### Development Commands

These commands can be run directly with `npx`:

```bash
# Run only Lambda tests
npx jest --selectProjects keycloak-lambda

# Run integration tests directly
npx jest --selectProjects integration --no-coverage

# Run integration tests via wrapper script (includes pre-flight checks)
./scripts/run-integration-tests.sh

# Run tests with coverage
npx jest --coverage

# Lint code (with auto-fix)
npx eslint --max-warnings 0 --fix "**/*.{js,ts}"

# Check linting (no auto-fix)
npx eslint --max-warnings 0 "**/*.{js,ts}"

# Format code
npx prettier --write "**/*.{ts,js}"

# Check formatting
npx prettier --check "**/*.{ts,js}"
```

### Testing

The project includes three test suites:

- **CDK Infrastructure Tests** (`test/*.test.ts`): Stack and construct assertions using CDK `Template`
- **Lambda Unit Tests** (`lambda/keycloak-config/test/`): Keycloak configuration Lambda tests with mocked AWS SDK
- **Integration Tests** (`test/integration/`): End-to-end verification against a deployed Keycloak instance

```bash
# Run unit/CDK tests (default)
npm test

# Run specific test file
npm test -- auth-server-stack.test.ts

# Run with verbose output
npm test -- --verbose
```

#### Integration Tests

The integration tests verify a deployed auth server is healthy and functioning. They read `deployment.json` to determine the target environment, then query CloudFormation stack exports and Secrets Manager for all connection details. No environment-specific values are hardcoded.

**What they test:**

| Test                  | Description                                                              |
| --------------------- | ------------------------------------------------------------------------ |
| Health check          | Keycloak URL returns HTTP 200 or 302                                     |
| Admin credentials     | Obtains an admin token from the master realm                             |
| Realm configuration   | Realm exists and is enabled (per `KEYCLOAK_AUTH_CONFIG`)                 |
| Client configuration  | Each configured client exists with correct settings                      |
| User configuration    | Each configured user exists and is enabled                               |
| OIDC Auth Code + PKCE | Full browser-simulated login flow returns access, refresh, and ID tokens |
| JWKS verification     | Access token signature validates against the Keycloak JWKS endpoint      |
| Userinfo              | Userinfo endpoint returns the expected username                          |

**Prerequisites:**

- A deployed auth server stack (both Network and Dataplane)
- `bin/deployment/deployment.json` configured to match the deployed environment
- Valid AWS credentials with access to CloudFormation and Secrets Manager

**Running:**

```bash
# Via npm script
npm run test:integration

# Via wrapper script (includes pre-flight checks for creds, config, and reachability)
./scripts/run-integration-tests.sh
```

**Conditional skip behavior:**

- Realm, client, and user tests skip if `KEYCLOAK_AUTH_CONFIG` is not set in `deployment.json`
- OIDC tests skip if there is no public client with `standardFlowEnabled` and a user with `generatePassword: true`

### Adding Features

1. Create new constructs in `lib/constructs/auth-server/`
2. Update the appropriate stack (`network-stack.ts` or `auth-server-stack.ts`)
3. Add configuration options to `load-deployment.ts`
4. Add comprehensive tests in `test/`
5. Update this documentation

## CloudFormation Outputs

The AuthServerStack exports the following outputs:

| Output                   | Description                                  |
| ------------------------ | -------------------------------------------- |
| `LoadBalancerDNS`        | DNS name of the Application Load Balancer    |
| `KeycloakUrl`            | URL to access Keycloak                       |
| `KeycloakAdminSecretArn` | ARN of the Keycloak admin credentials secret |

Access outputs via AWS CLI:

```bash
aws cloudformation describe-stacks \
  --stack-name MyAuthServer-Dataplane \
  --query 'Stacks[0].Outputs'
```
