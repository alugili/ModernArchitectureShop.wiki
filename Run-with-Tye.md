# Run with Tye 

## Tye install
This will install the newest available build from our CI.

`dotnet tool install -g Microsoft.Tye --version "0.5.0-*" --add-source https://pkgs.dev.azure.com/dnceng/public/_packaging/dotnet5/nuget/v3/index.json`


If you already have a build installed and you want to update, replace install with update:

`dotnet tool update -g Microsoft.Tye --version "0.5.0-*" --add-source https://pkgs.dev.azure.com/dnceng/public/_packaging/dotnet5/nuget/v3/index.json`


# Run with Tye

`tye run tye.yaml`