# Blazorade ID

Blazorade ID offers authentication and user identification services to all types of Blazor applications. Blazorade ID aims to unify the programming model for authentication across all Blazor application types, as far as possible.

## Getting Started

Get started with Blazorade Id by visiting the Getting Started page on the [Blazorade ID wiki](https://github.com/Blazorade/Blazorade-Id/wiki/GettingStarted). Also be sure to check out the sample applications included in the [Github repository for Blazorade ID](https://github.com/Blazorade/Blazorade-Id).

## Version Highlights

### v3.0.1

- Updated `Blazorade.Core` to v5.0.1.
- Updated ASP.NET Core and Microsoft.Extensions dependencies to v10.0.16 to address known vulnerabilities and keep the dependency versions aligned.

### v3.0.0

- Retargeted Blazorade ID to .NET 10. This is a breaking change; applications using this release must target .NET 10 or later.
- Updated ASP.NET Core dependencies to patched .NET 10 versions.

### v.2.2.0

- Implemented configurable authorization popup window size through properties on the `AuthorityOptions` class.

### v.2.1.0

- Added a static HTML page as the OAuth Callback URL to improve performance for callback handling.
- Improved error handling when silently refreshing tokens in IFrame so that if the IFrame operation indicates an error that needs user interaction, the authorization is retried using a popup window and an adjusted `prompt` parameter.
- Modified `BlazorAuthorizationCodeProvider` to respect the `EnableSilentAuthorizationCodeFlow` setting in `AuthorityOptions` when attempting to acquire tokens silently using a hidden `IFrame`.

### v2.0.0

- Removed references to Blazored libraries. Turned out that all Blazored libraries were archived and deprecated on the same day as we published the initial v1.0.0 of Blazorade ID. Blazored libraries have been replaced with JS Interop in Blazorade ID.
	- This is a breaking change in Blazorade ID, so we had to bump the major version to v2.0.0.
- Added functionality to attempt refreshing tokens silently using IFrames before opening up popups to refresh tokens.

### v1.0.0

Initial stable release of Blazorade ID.

### v1.0.0-rc.6

- Implemented updated service interfaces where methods now have `CancellationToken` parameters to support cancellation of asynchronous operations.
- Changed token store implementations to separate refresh token management into its own `IRefreshTokenStore` service interface.

### v1.0.0-rc.4

- Replaced `BlazorSignOutService` with `BlazorAuthenticationService` that combines sign-in and sign-out functionality into a single service implementation.

### v1.0.0-rc.3

- Added `IHttpRequestFactory` service interface to create HTTP requests for resources protected by access tokens managed by Blazorade ID.

### v1.0.0-rc.2

- Improved refresh token handling in token store implementations.
- Implemented log out functionality through the ISignOutService.
- Implemented a default sign-out service for Blazor applications.
- Renamed property store and token store implementations to better reflect what storage they use.

### v1.0.0-rc.1

Preparing for the first stable version. Even though Blazorade ID is designed to work with any OAuth/OIDC compliant identity provider, the first stable version will focus on Microsoft Entra ID and Microsoft Entra External ID.

Read more about Blazorade ID on the [Blazorade ID Wiki](https://github.com/Blazorade/Blazorade-Id/wiki).

### v1.0.0-beta.x

Working towards the first stable version.

### v1.0.0-alpha.2

- Updated reference to [`Blazorade.Id.Core`](https://www.nuget.org/packages/Blazorade.Id.Core).

### v1.0.0-alpha.1

Authentication and token acquisition works in both Blazor WebAssembly and Blazor Server applications.