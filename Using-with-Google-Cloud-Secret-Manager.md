# Google Cloud Secret Manager

Google Cloud Secret Manager allows you to store, manage, and access secrets as binary blobs or text strings.

## Module Configuration

Initialize the `SecretManagerServiceClient` and pass it to `SecretsModule`.

```typescript
// app.module.ts
import {Module} from '@nestjs/common';
import {SecretsModule} from '@floracodex/nestjs-secrets';
import {SecretManagerServiceClient} from '@google-cloud/secret-manager';

@Module({
    imports: [
        SecretsModule.forRoot({
            files: ['settings.yaml', 'settings.local.yaml'],
            isGlobal: true,
            // Client for Google Cloud Secret Manager (provider auto-detected or use provider: 'GoogleSecretManagerProvider')
            client: new SecretManagerServiceClient({
                // keyFilename: '/path/to/your-service-account-key.json', // Example for local/CI
                // projectId: 'your-gcp-project-id', // Can often be inferred by the environment
            })
        })
    ]
})
export class AppModule {
}
```

_Note: Authentication with Google Cloud services can be environment-dependent. Consult the official [Google Cloud Secret Manager client library documentation for Node.js](https://cloud.google.com/nodejs/docs/reference/secret-manager/latest_) for comprehensive guidance on authentication and project configuration._

## Recognized Secret Reference Format

In your configuration files, use the full resource name of the secret version:

* **Secret Version Resource Name:**
    * Format: `projects/<project-id>/secrets/<secret-id>/versions/<version-id_or_alias>`
    * Example: `projects/my-gcp-project/secrets/api_key_prod/versions/latest`
    * Example: `projects/my-gcp-project/secrets/db_password/versions/3`

## Example settings.yaml

```yaml
api:
    key: 'projects/my-gcp-project/secrets/api_key_prod/versions/latest'
database:
    password_v3: 'projects/my-gcp-project/secrets/db_password/versions/3'
```
