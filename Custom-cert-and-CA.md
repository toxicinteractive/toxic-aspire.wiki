# Custom certificate support
Custom HTTPS certificates can be used instead of the built in ASP.NET dev cert. Particularly useful when combined with a custom CA (see below).

If you provide a custom certificate in `ASPNETCORE_Kestrel__Certificates__Default__Path` or `CUSTOM_CERT_FILE` it will be propagated to all project, container and Javascript app resources in your app host. It needs to be a `.pfx` and you also need to specify the password in `ASPNETCORE_Kestrel__Certificates__Default__Password` or `CUSTOM_CERT_PASSWORD`.

# Custom CA support
If you have signed your custom cert with a custom CA you can provide it with `CUSTOM_CA_FILE` and it (and your custom certificate) will be trusted by all projects, containers and Javascript app resources in your app host. This will get rid of the untrusted self-signed certificate warning in your browser.