## Automatic resource naming
By calling `IDistributedApplicationBuilder.WithAzureNamingConvention()` you will get automatically renamed resources in Azure when running `aspire publish` or `aspire deploy`, according to a default naming convention, instead of having to manually configure the names yourself for each resource.

_NOTE: If you call this, you also need to provide the `AZURE__LOCATION` variable (suitably in appsettings.json) to avoid an error while publishing. This is used as the default location segment if no explicit resource location is set._

## Default naming convention
Call: `IDistributedApplicationBuilder.WithAzureNamingConvention("project")`.

Convention: `{Azure resource prefix}-{project}-{environment}-{region}`

Container app example: `ca-project-prod-swc`

## Specify a resource name
Call: `IDistributedApplicationBuilder.WithAzureNamingConvention("project")` and `IResourceBuilder.WithAzureWorkloadName("cms")`.

Convention: `{Azure resource prefix}-{project}-{workload}-{environment}-{region}`

Container app example: `ca-project-cms-prod-swc`

## Custom resolvers
You can add custom name resolvers for all the above segments if you want to customize your naming convention, including for specific resource types. Refer to the source code.

## More detailed information
Can be found in a blog post here: https://jrunestone.github.io/custom-azure-naming-convention-aspire/