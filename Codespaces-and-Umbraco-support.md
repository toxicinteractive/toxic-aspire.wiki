## GitHub Codespaces support
You can inject `Toxic.Aspire.Codespaces.CodespacesOptions` for detailed information about the currently running Codespace or simply check `DistributedApplicationExecutionContext.IsCodespace`.

## Umbraco support
If you annotate your Umbraco project resource with `IResourceBuilder.IsUmbraco()` the Codespaces URL service will automatically rewrite the `UMBRACO__CMS__WEBROUTING__UMBRACOAPPLICATIONURL` and `UMBRACO__CMS__SECURITY__BACKOFFICEHOST` settings with the correct Codespaces URL.