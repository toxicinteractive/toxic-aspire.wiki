## Exclude from manifest
Provides environment-specific versions of `ExcludeFromManifest()`, such as `ExcludeFromDevelopmentManifest`.

## GetProvisionableResource shortcut
Provides a simpler cleaner way of getting to the resource: `AzureResourceInfrastructure.GetProvisionableResource<T>()`.

## GitHub Codespaces detection
You can inject `Toxic.Aspire.Codespaces.CodespacesOptions` for detailed information about the Codespace or simply check `DistributedApplicationExecutionContext.IsCodespace`.



