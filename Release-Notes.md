# Latest
## [See latest release notes by tag](https://github.com/RxDave/Qactive/releases)

# 1.0.2.0
* Separated TCP dependencies into a new project (deployed as a NuGet package): Qactive.Providers.Tcp
* Some small refactoring, bug fixes and improvements.

##### Known Issues: 
* AppDomain security (used by the sandboxed service example) is permitting more operations than it used to in the original implementation. Not much has changed so I don't know yet if it's a difference between .NET 4.6 vs. the beta of .NET 4.5 that the original was written against, or whether it's a bug in Qactive code. Further investigation is required.

# 1.0.1.0
Initial release  
Not much changed since my original TCP Qbservable Provider except that serializable expressions were separated into another library and both libraries are also built into NuGet packages automatically (Release builds only).