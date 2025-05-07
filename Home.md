This Wiki provides comprehensive documentation for `NestJS Secrets`, a library designed to simplify configuration management and the integration of cloud provider secrets into your NestJS applications. Our goal is to help you keep your configurations clean, secure, and easy to manage across different environments.

If you're new to `NestJS Secrets`, we recommend starting with the [Installation & Setup](2.-Installation-&-Setup) guide, followed by the [Basic Usage Guide](4.-Basic-Usage-Guide).

For a quick overview of the library, please see the main project [README.md](https://github.com/floracodex/nestjs-secrets/blob/main/README.md) in our [GitHub Repository](https://github.com/floracodex/nestjs-secrets).

## Documentation Sections

### Getting Started
* **[Introduction](1.-Introduction-to-NestJS-Secrets)**
    * Learn about the challenges `NestJS Secrets` addresses, its core solutions, and when it's the right fit for your project.
* **[Installation & Setup](2.-Installation-&-Setup)**
    * Detailed instructions on installing the library, Node.js and NestJS compatibility, and setting up optional Cloud Provider SDKs.

### Core Concepts & Usage
* **[Core Concepts](3.-Core-Concepts)**
    * Understanding File Formats (YAML/JSON)
    * Directory Structure and File Paths for your configurations
    * Implementing Environment-Specific Configurations
    * How Configuration Merging and Precedence works
    * A Note on Native Secret Formats (how `NestJS Secrets` identifies secrets)
* **[Basic Usage Guide](4.-Basic-Usage-Guide)**
    * A step-by-step guide to loading configuration files, integrating `SecretsModule.forRoot()`, enabling secret resolution, and accessing your configuration values in services.

### Cloud Provider Integration
* **[Cloud Provider Integration Guides](5.-Cloud-Provider-Integration-Guides)**
    * [Using with AWS Parameter Store](5.1.-Using-with-AWS-Parameter-Store)
    * [Using with AWS Secrets Manager](5.2.-Using-with-AWS-Secrets-Manager)
    * [Using with Google Cloud Secret Manager](5.4.-Using-with-Google-Cloud-Secret-Manager)
    * [Using with Azure Key Vault](5.3.-Using-with-Azure-Key-Vault)

### Advanced Topics
* **[Advanced Usage](6.-Advanced-Usage)**
    * Creating Custom Secret Providers to integrate with any secret backend.
    * Full list of Module Registration Options for `SecretsModule.forRoot()`.
    * Manual Configuration with `SecretsLoaderService` for fine-grained control.

### Community
* **[Contributing Guidelines](7.-Contributing-Guidelines)**
    * Information on how to report issues, suggest features, and contribute code to `NestJS Secrets`.

---

We hope this documentation helps you leverage all the features of `NestJS Secrets` effectively! If you have questions or run into issues, please don't hesitate to [open an issue](https://github.com/floracodex/nestjs-secrets/issues) on our GitHub repository.
