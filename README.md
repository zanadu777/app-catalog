# App catalog

This repository holds the public application catalog consumed by App Launcher.
Private signing keys are stored as GitHub Actions secrets and must never be
committed.

The catalog is a UTF-8 JSON file signed as exact bytes using Minisign. Its
signature is distributed separately through the `catalog-latest` GitHub
release. The launcher must obtain the catalog verification key through a
trusted local configuration, never from the catalog itself. An app package is
signed separately using that app's own key.

## Catalog shape

The following is an example, not a valid catalog until `public_key` is replaced
with the complete app public key in Minisign's public-key file format:

```json
{
  "schema_version": 1,
  "apps": [
    {
      "id": "er-diagrams",
      "name": "ER Diagrams",
      "repository": "zanadu777/er-diagrams",
      "windows_x64": {
        "asset_pattern": "er-diagrams-{version}-windows-x64.zip",
        "executable": "er-diagrams.exe",
        "public_key": "REPLACE_WITH_MINISIGN_PUBLIC_KEY"
      }
    }
  ]
}
```

The `{version}` placeholder is replaced with the GitHub release tag, such as
`v0.1.0`. JSON strings must encode newlines in the public key as `\n`. Create separate unencrypted catalog and app-package signing keypairs outside
the repositories. Never commit a private key. Configure the catalog private
key as the `APP_CATALOG_MINISIGN_SECRET_KEY` Actions secret; embed its public
key in the launcher. Push a production `catalog.json` to `main` or run **Sign
and publish catalog** manually to sign and publish the catalog.
