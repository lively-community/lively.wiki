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
    <PackageReference Include="Magick.NET-Q16-x86" Version="7.21.1" />
    <PackageReference Include="Microsoft.Toolkit.Wpf.UI.Controls" Version="6.1.2" />
    <PackageReference Include="Microsoft.Toolkit.Wpf.UI.XamlHost" Version="6.1.2" />
    <PackageReference Include="Microsoft.Windows.Compatibility" Version="3.1.1" />
    <PackageReference Include="ModernWpfUI" Version="0.9.1" />
    <PackageReference Include="Mpv.NET" Version="1.1.1" />
    <PackageReference Include="Newtonsoft.Json" Version="12.0.3" />
    <PackageReference Include="NLog" Version="4.7.4" />
    <PackageReference Include="Octokit" Version="0.48.0" />
    <PackageReference Include="RawInput.Sharp" Version="0.0.3" />
    <PackageReference Include="Sentinel.NLogViewer" Version="1.3.0" />
    <PackageReference Include="SharpZipLib" Version="1.2.0" />
  </ItemGroup>
```
### Project Structure
