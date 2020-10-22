# QuickStart

**Required**
* https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes-preview    Visual Studio 2019
* https://www.docker.com/products/docker-desktop Docker Desktop

**Build and Start the Shop**
1) Install tye
`dotnet tool install -g Microsoft.Tye --version "0.4.0-alpha.20371.1"`

2) Start tye-min.yaml
`tye run tye-min.yaml`

3) Open the ModernArchitectureShop.sln with latest **Visual Studio 2019 **preview

4) Select the Start up projects as shown below:
![start up projects](https://github.com/alugili/ModernArchitectureShop/blob/master/docs/Startup_Projects.JPG)

_PRESS **F5 **and enjoy it!_

Alternatively to Visual Studio 2019

Install Dapr
1) powershell -Command "iwr -useb https://raw.githubusercontent.com/dapr/cli/master/install/install.ps1 | iex"
2) Execute  dapr_start.ps1 


