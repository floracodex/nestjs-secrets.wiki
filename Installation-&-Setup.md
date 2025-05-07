# Installation & Setup

First, install the library along with NestJS's core configuration module:

```bash
# Using npm
npm install @floracodex/nestjs-secrets @nestjs/config

# Using yarn
yarn add @floracodex/nestjs-secrets @nestjs/config
```

Note: `@floracodex/nestjs-secrets` builds upon and extends NestJS's own `ConfigModule` (`@nestjs/config`), which is why `@nestjs/config` is a required peer dependency.

### Requirements

* **Node.js:** `^18.x || ^20.x || ^22.x` (Node.js 18.x or newer is recommended, preferably an active LTS version as of May 2025)
* **NestJS:** Requires NestJS version `^10.0.0` or `^11.0.0`.
* `@nestjs/config`: Requires `@nestjs/config` version `^3.0.0` or `^4.0.0`.

## Install Cloud Provider SDKs (Optional)

Next, install the Software Development Kits (SDKs) for the specific cloud providers you intend to use. These are optional peer dependencies; only install the ones relevant to your project. It's generally recommended to use recent, stable versions of these SDKs.

### AWS

Install the AWS SDK v3 clients if you plan to use AWS Parameter Store and/or AWS Secrets Manager.

```bash
# For AWS Parameter Store
npm install @aws-sdk/client-ssm
# or using yarn
yarn add @aws-sdk/client-ssm

# For AWS Secrets Manager
npm install @aws-sdk/client-secrets-manager
# or using yarn
yarn add @aws-sdk/client-secrets-manager
````

_You can install one or both, depending on your application's needs._

### Azure Key Vault

Install the Azure SDKs for Key Vault Secrets. The `@azure/identity` package is also typically required for authentication, but is not included as a peer dependency of this library.

```bash
# Using npm
npm install @azure/keyvault-secrets @azure/identity

# Using yarn
yarn add @azure/keyvault-secrets @azure/identity
```

### Google Cloud Secret Manager

Install the Google Cloud Secret Manager client library.

```bash
# Using npm
npm install @google-cloud/secret-manager

# Using yarn
yarn add @google-cloud/secret-manager
```
