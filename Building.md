**Note: This article is under construction.**
### Requirements
Lively is built using Visual Studio Community 2019 and require:
1. .Net Core cross-platform development
2. .Net Core 3.1 SDK
3. Windows 10 1903 SDK
4. .NET Desktop Development
5. Universal Windows Platform Development

The libraries used are from nuget package manager, just restore them within visual studio.

Alternatively the list of libraries used for each project can be seen in the respective .csproj file.
```
  <ItemGroup>
    <PackageReference Include="DesktopBridge.Helpers" Version="1.2.2" />
    <PackageReference Include="LibVLCSharp.WPF" Version="3.4.7" />
    ...
  </ItemGroup>
```
Lively is a 32bit application and build is tested for only x86, so set CPU to x86 from Any CPU.

### Project Structure
Lively is a WPF(Windows Presentation Foundation) application hosting native UWP(Universal Windows Platform) controls using XAML Island.

Further read:
https://docs.microsoft.com/en-us/windows/apps/desktop/modernize/host-custom-control-with-xaml-islands

