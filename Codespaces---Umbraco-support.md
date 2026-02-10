## GitHub Codespaces support
Detects whether Aspire is running in a GitHub Codespace and provides the `ExecutionContext.IsCodespace` property.
_NOTE: This is automatically bootstrapped when calling `IDistributedApplicationBuilder.WithToxicDefaults()`._

## Umbraco support
If you annotate your Umbraco project resource with `IResourceBuilder.IsUmbraco()` the Codespaces URL service will automatically rewrite the `UMBRACO__CMS__WEBROUTING__UMBRACOAPPLICATIONURL` and `UMBRACO__CMS__SECURITY__BACKOFFICEHOST` settings with the correct Codespaces URL.