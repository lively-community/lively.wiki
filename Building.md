**Note: This article is under construction.**
### Requirements
Lively is built using Visual Studio Community 2019 and require:
1. .Net Core cross-platform development
2. .Net Core 3.1 SDK
3. Windows 10 1903 SDK
4. .NET Desktop Development
5. Universal Windows Platform Development

The libraries used are from nuget, just restore them within visual studio.

The list of libraries used for each project can be seen in the respective .csproj file.
```
  <ItemGroup>
    <PackageReference Include="DesktopBridge.Helpers" Version="1.2.2" />
    <PackageReference Include="LibVLCSharp.WPF" Version="3.4.7" />
    ...
  </ItemGroup>
```
### Project Structure
