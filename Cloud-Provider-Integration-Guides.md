# Cloud Provider Integration Guides

`NestJS Secrets` supports integration with several major cloud secret management services. This section provides detailed guides on how to configure the library and use the correct native secret reference formats for each supported provider.

* **[AWS Parameter Store](Using-with-AWS-Parameter-Store)**
* **[AWS Secrets Manager](Using-with-AWS-Secrets-Manager)**
* **[Google Cloud Secret Manager](Using-with-Google-Cloud-Secret-Manager)**
* **[Azure Key Vault](Using-with-Azure-Key-Vault)**

For each guide, you will typically find:

* Instructions for configuring the `SecretsModule` with the provider's SDK client.
* Detailed explanations and examples of the recognized native secret reference formats.
* Example `settings.yaml` snippets demonstrating these formats in use.

If you are looking to add support for a provider not listed here, please see our [Contributing Guidelines](Contributing-Guidelines).
