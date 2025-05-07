# Azure Key Vault

> **Development Status:** Initial support for Azure Key Vault is based on the Azure SDK documentation. We are actively seeking community feedback and real-world testing to confirm seamless operation. Please share your experiences or help us test!

Azure Key Vault enables you to safeguard cryptographic keys and other secrets used by cloud apps and services.

## Module Configuration

Initialize the `SecretClient` using a vault URL and a credential object (e.g., `DefaultAzureCredential` from `@azure/identity`) and pass it to `SecretsModule`.

```typescript
// app.module.ts
import {Module} from '@nestjs/common';
import {SecretsModule} from '@floracodex/nestjs-secrets';
import {SecretClient} from '@azure/keyvault-secrets';
import {DefaultAzureCredential} from '@azure/identity';

@Module({
    imports: [
        SecretsModule.forRoot({
            files: ['settings.yaml', 'settings.local.yaml'],
            isGlobal: true,
            // Client for Azure Key Vault (provider auto-detected or use provider: 'AzureKeyVaultProvider')
            client: new SecretClient(
                `https://your-vault-name.vault.azure.net`, // Replace with your Key Vault URL
                new DefaultAzureCredential()
            )
        })
    ]
})
export class AppModule {
}
```

_Note: `DefaultAzureCredential` is recommended for most scenarios as it attempts multiple authentication methods. Consult the official Azure SDK for JavaScript documentation for details on the [Azure Key Vault Secrets client library](https://learn.microsoft.com/en-us/javascript/api/@azure/keyvault-secrets/) and the [Azure Identity client library](https://learn.microsoft.com/en-us/javascript/api/@azure/identity/)._

## Recognized Secret Reference Formats

In your configuration files, use the secret's URI (often referred to as Secret Identifier):

1. **Secret URI (without version):** Fetches the latest version of the secret.
    * Format: `https://<your-vault-name>.vault.azure.net/secrets/<secret-name>`
    * Example: `https://mykeyvaultprod.vault.azure.net/secrets/DatabasePassword`
1. **Secret URI (with version):** Fetches a specific version of the secret.
    * Format: `https://<your-vault-name>.vault.azure.net/secrets/<secret-name>/<secret-version-id>`
    * Example: `https://mykeyvaultprod.vault.azure.net/secrets/ApiKey/0123456789abcdef0123456789abcdef`

## Example `settings.yaml`

```yaml
database:
    # Using Secret URI (latest version)
    password: '[https://mykeyvaultprod.vault.azure.net/secrets/DatabasePassword](https://mykeyvaultprod.vault.azure.net/secrets/DatabasePassword)'
service_x:
    # Using Secret URI (specific version)
    api_token: '[https://mykeyvaultprod.vault.azure.net/secrets/ServiceXToken/0123456789abcdef0123456789abcdef](https://mykeyvaultprod.vault.azure.net/secrets/ServiceXToken/0123456789abcdef0123456789abcdef)'
```
