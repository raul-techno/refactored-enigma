Treat this as a replacement project, not a library upgrade. Keep your **ASP.NET Core Identity/local user database** and most of your upstream-provider login code, but replace IdentityServer4’s server/persisted-grant/client/scope pieces with OpenIddict’s **server**, **validation**, and EF stores.

As of the current package/docs I found, the production-stable package line is **OpenIddict 7.5.0**; NuGet also shows a newer prerelease, and the GitHub release notes show **8.0.0-preview.1**, so I would target **7.5.0** for production unless you deliberately want prerelease behavior. IdentityServer4 itself is archived and no longer maintained, and its repository notes that it went out of support when .NET Core 3.1 reached end of support on **13 December 2022**. ([nuget.org][1])

## 1. Conceptual mapping

| IdentityServer4 quickstart concept              | OpenIddict replacement                                                                        |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `services.AddIdentityServer()`                  | `services.AddOpenIddict().AddServer(...)`                                                     |
| `app.UseIdentityServer()`                       | `app.UseAuthentication(); app.UseAuthorization();` with OpenIddict ASP.NET Core integration   |
| `AddDeveloperSigningCredential()`               | `AddDevelopmentSigningCertificate()` / real certs in production                               |
| `AddAspNetIdentity<ApplicationUser>()`          | Keep ASP.NET Core Identity; OpenIddict uses the cookie principal you create                   |
| `Config.Clients` / `AddInMemoryClients`         | Seed `OpenIddictApplicationDescriptor` records                                                |
| `IdentityResources`                             | Register scopes such as `openid`, `profile`, `email`, `roles`; expose claims via destinations |
| `ApiScopes` / `ApiResources`                    | Seed `OpenIddictScopeDescriptor`, usually with `Resources = { "api-name" }`                   |
| `PersistedGrants`                               | OpenIddict authorizations/tokens tables                                                       |
| Quickstart Account/Login/ExternalLogin UI       | Keep most of it, remove `IIdentityServerInteractionService` usage                             |
| `IdentityServer4.AccessTokenValidation` in APIs | `OpenIddict.Validation.AspNetCore` or JWT bearer validation                                   |

OpenIddict is split into **client**, **server**, and **validation** stacks, so your authority project usually uses server + validation, while your APIs use validation, and your upstream ADFS/WSO2 login can either stay on ASP.NET Core external auth handlers or move to the OpenIddict client stack. ([OpenIddict][2])

## 2. Upgrade/runtime baseline

If your IdentityServer4 4.1.2 app is still on `netcoreapp3.1`, move it to a supported runtime first; I would choose **.NET 8 LTS** or your organization’s current .NET standard. OpenIddict 7.x docs list ASP.NET Core 8/9/10 as supported for the ASP.NET Core integration and explicitly discourage staying on older unsupported TFMs such as .NET 6. ([OpenIddict][3])

Install these in the authority project:

```xml
<ItemGroup>
  <PackageReference Include="OpenIddict.AspNetCore" Version="7.5.0" />
  <PackageReference Include="OpenIddict.EntityFrameworkCore" Version="7.5.0" />
</ItemGroup>
```

Those are the same packages shown in the OpenIddict “create your own server” guide. ([OpenIddict][4])

## 3. Replace IdentityServer registration

Remove IdentityServer4 packages and code like this:

```csharp
services.AddIdentityServer()
    .AddAspNetIdentity<ApplicationUser>()
    .AddInMemoryClients(Config.Clients)
    .AddInMemoryIdentityResources(Config.IdentityResources)
    .AddInMemoryApiScopes(Config.ApiScopes)
    .AddDeveloperSigningCredential();

app.UseIdentityServer();
```

Add OpenIddict to the same ASP.NET Core Identity database context:

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using OpenIddict.Abstractions;
using OpenIddict.Server.AspNetCore;
using static OpenIddict.Abstractions.OpenIddictConstants;

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();

builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));

    // Adds OpenIddict tables to the EF Core model.
    options.UseOpenIddict();
});

builder.Services
    .AddIdentity<ApplicationUser, IdentityRole>()
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddDefaultTokenProviders()
    .AddDefaultUI();

builder.Services.AddOpenIddict()
    .AddCore(options =>
    {
        options.UseEntityFrameworkCore()
               .UseDbContext<ApplicationDbContext>();
    })
    .AddServer(options =>
    {
        // Keep IdentityServer4-compatible paths where possible.
        options.SetAuthorizationEndpointUris("/connect/authorize")
               .SetTokenEndpointUris("/connect/token")
               .SetUserInfoEndpointUris("/connect/userinfo")
               .SetEndSessionEndpointUris("/connect/endsession");

        // Enable only the flows you actually use.
        options.AllowAuthorizationCodeFlow()
               .AllowRefreshTokenFlow()
               .AllowClientCredentialsFlow();

        // Add password flow only if you already depend on ROPC and cannot remove it yet.
        // options.AllowPasswordFlow();

        options.RegisterScopes(
            Scopes.Email,
            Scopes.Profile,
            Scopes.Roles,
            "api1");

        // Development only. Use real persisted certs/keys in production.
        options.AddDevelopmentEncryptionCertificate()
               .AddDevelopmentSigningCertificate();

        // Important migration option:
        // IdentityServer4 normally issued readable signed JWT access tokens.
        // OpenIddict encrypts access tokens by default. If your APIs/clients expect
        // plain signed JWTs, either move APIs to OpenIddict validation or disable
        // access-token encryption.
        //
        // options.DisableAccessTokenEncryption();

        options.UseAspNetCore()
               .EnableAuthorizationEndpointPassthrough()
               .EnableTokenEndpointPassthrough()
               .EnableUserInfoEndpointPassthrough()
               .EnableEndSessionEndpointPassthrough()
               .EnableStatusCodePagesIntegration();
    })
    .AddValidation(options =>
    {
        // Use this when APIs are hosted in the same project as the authority.
        options.UseLocalServer();
        options.UseAspNetCore();
    });
```

OpenIddict requires the ASP.NET Core authentication middleware to be in the right place: after routing/CORS and before endpoint execution. ([OpenIddict][4])

```csharp
var app = builder.Build();

app.UseForwardedHeaders();

app.UseRouting();
app.UseCors();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapRazorPages();

await SeedOpenIddictAsync(app.Services);

await app.RunAsync();
```

Do **not** disable the HTTPS/transport-security requirement in production. If OpenIddict rejects requests behind a reverse proxy, fix forwarded headers and the original request scheme instead. ([OpenIddict][3])

## 4. Add OpenIddict EF migrations

Your `ApplicationDbContext` can continue deriving from `IdentityDbContext<ApplicationUser>`:

```csharp
public sealed class ApplicationDbContext : IdentityDbContext<ApplicationUser>
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

Then create/apply a migration:

```bash
dotnet ef migrations add AddOpenIddict
dotnet ef database update
```

The OpenIddict EF integration adds tables for applications, authorizations, scopes, and tokens. ([OpenIddict][5])

## 5. Seed clients and scopes

In IdentityServer4 quickstarts, client/scope data is often in `Config.cs`. In OpenIddict, seed it into the database.

```csharp
using OpenIddict.Abstractions;
using static OpenIddict.Abstractions.OpenIddictConstants;

static async Task SeedOpenIddictAsync(IServiceProvider services)
{
    await using var scope = services.CreateAsyncScope();

    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    await context.Database.MigrateAsync();

    var scopeManager =
        scope.ServiceProvider.GetRequiredService<IOpenIddictScopeManager>();

    if (await scopeManager.FindByNameAsync("api1") is null)
    {
        await scopeManager.CreateAsync(new OpenIddictScopeDescriptor
        {
            Name = "api1",
            DisplayName = "Main API",
            Resources =
            {
                "api1"
            }
        });
    }

    var appManager =
        scope.ServiceProvider.GetRequiredService<IOpenIddictApplicationManager>();

    if (await appManager.FindByClientIdAsync("mvc") is null)
    {
        await appManager.CreateAsync(new OpenIddictApplicationDescriptor
        {
            ClientId = "mvc",
            ClientSecret = "replace-with-a-strong-secret",
            DisplayName = "MVC client",
            ApplicationType = ApplicationTypes.Web,
            ClientType = ClientTypes.Confidential,
            ConsentType = ConsentTypes.Implicit,

            RedirectUris =
            {
                new Uri("https://localhost:5002/signin-oidc")
            },

            PostLogoutRedirectUris =
            {
                new Uri("https://localhost:5002/signout-callback-oidc")
            },

            Permissions =
            {
                Permissions.Endpoints.Authorization,
                Permissions.Endpoints.EndSession,
                Permissions.Endpoints.Token,

                Permissions.GrantTypes.AuthorizationCode,
                Permissions.GrantTypes.RefreshToken,

                Permissions.ResponseTypes.Code,

                Permissions.Scopes.Email,
                Permissions.Scopes.Profile,
                Permissions.Scopes.Roles,
                Permissions.Prefixes.Scope + "api1"
            },

            Requirements =
            {
                Requirements.Features.ProofKeyForCodeExchange
            }
        });
    }

    if (await appManager.FindByClientIdAsync("machine") is null)
    {
        await appManager.CreateAsync(new OpenIddictApplicationDescriptor
        {
            ClientId = "machine",
            ClientSecret = "replace-with-a-strong-secret",
            DisplayName = "Machine-to-machine client",
            ClientType = ClientTypes.Confidential,

            Permissions =
            {
                Permissions.Endpoints.Token,
                Permissions.GrantTypes.ClientCredentials,
                Permissions.Prefixes.Scope + "api1"
            }
        });
    }
}
```

OpenIddict permissions are important: applications must be allowed to use the endpoints, grant types, scopes, and response types they request, otherwise OpenIddict will reject the request. The built-in `openid` and `offline_access` scopes are special-cased and do not require explicit client scope permissions. ([OpenIddict][6])

## 6. Replace the IdentityServer4 interaction/controller layer

IdentityServer4 quickstart UI code often depends on:

```csharp
IIdentityServerInteractionService
IClientStore
IResourceStore
```

Remove those dependencies. OpenIddict will validate the protocol request, but **you** provide the user principal and claims that become tokens. OpenIddict’s docs explicitly call out that a custom authorization controller is required to create tokens from your identities/claims. ([OpenIddict][4])

A minimal authorization/token/logout controller looks like this:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http.Extensions;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.IdentityModel.Tokens;
using OpenIddict.Abstractions;
using OpenIddict.Server.AspNetCore;
using static OpenIddict.Abstractions.OpenIddictConstants;

public sealed class AuthorizationController : Controller
{
    private readonly IOpenIddictApplicationManager _applicationManager;
    private readonly IOpenIddictScopeManager _scopeManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly UserManager<ApplicationUser> _userManager;

    public AuthorizationController(
        IOpenIddictApplicationManager applicationManager,
        IOpenIddictScopeManager scopeManager,
        SignInManager<ApplicationUser> signInManager,
        UserManager<ApplicationUser> userManager)
    {
        _applicationManager = applicationManager;
        _scopeManager = scopeManager;
        _signInManager = signInManager;
        _userManager = userManager;
    }

    [HttpGet("~/connect/authorize")]
    [HttpPost("~/connect/authorize")]
    [IgnoreAntiforgeryToken]
    public async Task<IActionResult> Authorize()
    {
        var request = HttpContext.GetOpenIddictServerRequest()
            ?? throw new InvalidOperationException("The OpenID Connect request cannot be retrieved.");

        var result = await HttpContext.AuthenticateAsync(IdentityConstants.ApplicationScheme);

        if (!result.Succeeded || request.HasPromptValue(PromptValues.Login))
        {
            if (request.HasPromptValue(PromptValues.None))
            {
                return Forbid(
                    authenticationSchemes: OpenIddictServerAspNetCoreDefaults.AuthenticationScheme,
                    properties: new AuthenticationProperties(new Dictionary<string, string?>
                    {
                        [OpenIddictServerAspNetCoreConstants.Properties.Error] =
                            Errors.LoginRequired,
                        [OpenIddictServerAspNetCoreConstants.Properties.ErrorDescription] =
                            "The user is not logged in."
                    }));
            }

            return Challenge(
                new AuthenticationProperties
                {
                    RedirectUri = Request.GetEncodedUrl()
                },
                IdentityConstants.ApplicationScheme);
        }

        var user = await _userManager.GetUserAsync(result.Principal!)
            ?? throw new InvalidOperationException("The user details cannot be retrieved.");

        var identity = new ClaimsIdentity(
            authenticationType: TokenValidationParameters.DefaultAuthenticationType,
            nameType: Claims.Name,
            roleType: Claims.Role);

        identity.SetClaim(Claims.Subject, await _userManager.GetUserIdAsync(user))
                .SetClaim(Claims.Email, await _userManager.GetEmailAsync(user))
                .SetClaim(Claims.Name, await _userManager.GetUserNameAsync(user))
                .SetClaim(Claims.PreferredUsername, await _userManager.GetUserNameAsync(user))
                .SetClaims(Claims.Role, await _userManager.GetRolesAsync(user));

        identity.SetScopes(request.GetScopes());
        identity.SetResources(await _scopeManager
            .ListResourcesAsync(identity.GetScopes())
            .ToListAsync());

        identity.SetDestinations(GetDestinations);

        return SignIn(
            new ClaimsPrincipal(identity),
            OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
    }

    [HttpPost("~/connect/token")]
    [IgnoreAntiforgeryToken]
    [Produces("application/json")]
    public async Task<IActionResult> Exchange()
    {
        var request = HttpContext.GetOpenIddictServerRequest()
            ?? throw new InvalidOperationException("The OpenID Connect request cannot be retrieved.");

        if (request.IsAuthorizationCodeGrantType() ||
            request.IsRefreshTokenGrantType())
        {
            var result = await HttpContext.AuthenticateAsync(
                OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);

            var subject = result.Principal?.GetClaim(Claims.Subject);
            if (string.IsNullOrEmpty(subject))
            {
                return Forbid(OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
            }

            var user = await _userManager.FindByIdAsync(subject);
            if (user is null || !await _signInManager.CanSignInAsync(user))
            {
                return Forbid(
                    authenticationSchemes: OpenIddictServerAspNetCoreDefaults.AuthenticationScheme,
                    properties: new AuthenticationProperties(new Dictionary<string, string?>
                    {
                        [OpenIddictServerAspNetCoreConstants.Properties.Error] =
                            Errors.InvalidGrant,
                        [OpenIddictServerAspNetCoreConstants.Properties.ErrorDescription] =
                            "The token is no longer valid."
                    }));
            }

            var identity = new ClaimsIdentity(
                result.Principal!.Claims,
                authenticationType: TokenValidationParameters.DefaultAuthenticationType,
                nameType: Claims.Name,
                roleType: Claims.Role);

            identity.SetClaim(Claims.Subject, await _userManager.GetUserIdAsync(user))
                    .SetClaim(Claims.Email, await _userManager.GetEmailAsync(user))
                    .SetClaim(Claims.Name, await _userManager.GetUserNameAsync(user))
                    .SetClaim(Claims.PreferredUsername, await _userManager.GetUserNameAsync(user))
                    .SetClaims(Claims.Role, await _userManager.GetRolesAsync(user));

            identity.SetDestinations(GetDestinations);

            return SignIn(
                new ClaimsPrincipal(identity),
                OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
        }

        if (request.IsClientCredentialsGrantType())
        {
            var application = await _applicationManager.FindByClientIdAsync(request.ClientId!)
                ?? throw new InvalidOperationException("The client application cannot be found.");

            var identity = new ClaimsIdentity(
                authenticationType: TokenValidationParameters.DefaultAuthenticationType,
                nameType: Claims.Name,
                roleType: Claims.Role);

            identity.SetClaim(
                Claims.Subject,
                await _applicationManager.GetClientIdAsync(application));

            identity.SetClaim(
                Claims.Name,
                await _applicationManager.GetDisplayNameAsync(application));

            identity.SetScopes(request.GetScopes());
            identity.SetResources(await _scopeManager
                .ListResourcesAsync(identity.GetScopes())
                .ToListAsync());

            identity.SetDestinations(GetDestinations);

            return SignIn(
                new ClaimsPrincipal(identity),
                OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
        }

        throw new InvalidOperationException("The specified grant type is not supported.");
    }

    [Authorize(AuthenticationSchemes = OpenIddictServerAspNetCoreDefaults.AuthenticationScheme)]
    [HttpGet("~/connect/userinfo")]
    [HttpPost("~/connect/userinfo")]
    public async Task<IActionResult> UserInfo()
    {
        var subject = User.GetClaim(Claims.Subject);
        if (string.IsNullOrEmpty(subject))
        {
            return Challenge(OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
        }

        var user = await _userManager.FindByIdAsync(subject);
        if (user is null)
        {
            return Challenge(OpenIddictServerAspNetCoreDefaults.AuthenticationScheme);
        }

        var claims = new Dictionary<string, object>(StringComparer.Ordinal)
        {
            [Claims.Subject] = await _userManager.GetUserIdAsync(user)
        };

        if (User.HasScope(Scopes.Email))
        {
            claims[Claims.Email] = await _userManager.GetEmailAsync(user) ?? string.Empty;
        }

        if (User.HasScope(Scopes.Profile))
        {
            claims[Claims.Name] = await _userManager.GetUserNameAsync(user) ?? string.Empty;
            claims[Claims.PreferredUsername] = await _userManager.GetUserNameAsync(user) ?? string.Empty;
        }

        if (User.HasScope(Scopes.Roles))
        {
            claims[Claims.Role] = await _userManager.GetRolesAsync(user);
        }

        return Ok(claims);
    }

    [HttpGet("~/connect/endsession")]
    public IActionResult Logout() => View();

    [HttpPost("~/connect/endsession")]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> LogoutPost()
    {
        await _signInManager.SignOutAsync();

        return SignOut(
            authenticationSchemes: OpenIddictServerAspNetCoreDefaults.AuthenticationScheme,
            properties: new AuthenticationProperties
            {
                RedirectUri = "/"
            });
    }

    private static IEnumerable<string> GetDestinations(Claim claim)
    {
        switch (claim.Type)
        {
            case Claims.Name:
            case Claims.PreferredUsername:
                yield return Destinations.AccessToken;

                if (claim.Subject!.HasScope(Scopes.Profile))
                    yield return Destinations.IdentityToken;

                yield break;

            case Claims.Email:
                yield return Destinations.AccessToken;

                if (claim.Subject!.HasScope(Scopes.Email))
                    yield return Destinations.IdentityToken;

                yield break;

            case Claims.Role:
                yield return Destinations.AccessToken;

                if (claim.Subject!.HasScope(Scopes.Roles))
                    yield return Destinations.IdentityToken;

                yield break;

            case "AspNet.Identity.SecurityStamp":
                yield break;

            default:
                yield return Destinations.AccessToken;
                yield break;
        }
    }
}
```

The **claim destinations** part is not optional if you expect claims to appear in access tokens or identity tokens: OpenIddict intentionally does not copy arbitrary claims into access/identity tokens except `sub`; you must mark each claim for the access token, identity token, or both. ([OpenIddict][7])

## 7. Keep local login and external login, but simplify the quickstart UI

Your local username/password login can remain ASP.NET Core Identity:

```csharp
var result = await _signInManager.PasswordSignInAsync(
    model.Username,
    model.Password,
    model.RememberLogin,
    lockoutOnFailure: true);

if (result.Succeeded)
{
    return LocalRedirect(model.ReturnUrl ?? "/");
}
```

The IdentityServer4 quickstart typically asks `IIdentityServerInteractionService` whether a `returnUrl` is valid. With the OpenIddict approach above, your `returnUrl` should normally be a local `/connect/authorize?...` URL, so validate it with normal ASP.NET Core local URL checks before redirecting.

## 8. Upstream ADFS and WSO2

You have two good options.

### Option A: Keep ASP.NET Core external auth handlers

This is the least disruptive option. Keep your ADFS/WSO2 `.AddOpenIdConnect(...)`, `.AddWsFederation(...)`, or SAML handler registrations. OpenIddict does not care how the user got into the local cookie; it only cares that your `/connect/authorize` endpoint can authenticate a local principal.

Example for OIDC upstream providers:

```csharp
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;

builder.Services.AddAuthentication()
    .AddOpenIdConnect("adfs", "ADFS", options =>
    {
        options.SignInScheme = IdentityConstants.ExternalScheme;

        options.Authority = "https://adfs.example.com/adfs";
        options.ClientId = builder.Configuration["Authentication:Adfs:ClientId"];
        options.ClientSecret = builder.Configuration["Authentication:Adfs:ClientSecret"];

        options.ResponseType = OpenIdConnectResponseType.Code;
        options.UsePkce = true;

        options.CallbackPath = "/signin-adfs";
        options.SaveTokens = true;

        options.Scope.Clear();
        options.Scope.Add("openid");
        options.Scope.Add("profile");
        options.Scope.Add("email");
    })
    .AddOpenIdConnect("wso2", "WSO2", options =>
    {
        options.SignInScheme = IdentityConstants.ExternalScheme;

        // Use Authority if WSO2 exposes standard discovery at:
        // {issuer}/.well-known/openid-configuration.
        // Otherwise set MetadataAddress explicitly.
        options.Authority = "https://wso2.example.com/oauth2/token";
        options.MetadataAddress =
            "https://wso2.example.com/oauth2/token/.well-known/openid-configuration";

        options.ClientId = builder.Configuration["Authentication:Wso2:ClientId"];
        options.ClientSecret = builder.Configuration["Authentication:Wso2:ClientSecret"];

        options.ResponseType = OpenIdConnectResponseType.Code;
        options.UsePkce = true;

        options.CallbackPath = "/signin-wso2";
        options.SaveTokens = true;

        options.Scope.Clear();
        options.Scope.Add("openid");
        options.Scope.Add("profile");
        options.Scope.Add("email");
    });
```

WSO2 documents OIDC discovery endpoints and shows the common `https://<host>:9443/oauth2/token/.well-known/openid-configuration` style endpoint; adjust this to your tenant/issuer setup. ([is.docs.wso2.com][8])

### Option B: Use OpenIddict Client for upstream providers

OpenIddict also has a client stack and WebIntegration package. It supports many providers and lists **Active Directory Federation Services** among supported services; it can be used independently of the OpenIddict server feature. ([OpenIddict][9])

Use this if you want OpenIddict to manage upstream state tokens, replay protection, and provider registrations. The trade-off is that the OpenIddict client is stateful by default and uses its token store to protect callback state, so database storage is required for interactive web-client flows. ([OpenIddict][10])

For your migration, I would start with **Option A** unless your existing external provider code is messy or you specifically want the OpenIddict client stack.

## 9. Migrate APIs

If an API is in the same project as the authority, this is enough:

```csharp
builder.Services.AddOpenIddict()
    .AddValidation(options =>
    {
        options.UseLocalServer();
        options.UseAspNetCore();
    });
```

Then protect controllers:

```csharp
using Microsoft.AspNetCore.Authorization;
using OpenIddict.Validation.AspNetCore;

[Authorize(AuthenticationSchemes = OpenIddictValidationAspNetCoreDefaults.AuthenticationScheme)]
[ApiController]
[Route("api/[controller]")]
public class ValuesController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        if (!User.HasScope("api1"))
        {
            return Forbid(
                authenticationSchemes: OpenIddictValidationAspNetCoreDefaults.AuthenticationScheme);
        }

        return Ok(new { message = "Authenticated" });
    }
}
```

If the API is separate, configure remote validation:

```csharp
builder.Services.AddOpenIddict()
    .AddValidation(options =>
    {
        options.SetIssuer("https://identity.example.com/");
        options.AddAudiences("api1");

        options.UseSystemNetHttp();
        options.UseAspNetCore();
    });
```

One important difference from IdentityServer4: OpenIddict uses signed/encrypted JWTs by default and can also use ASP.NET Core Data Protection tokens. If your API is separate and you keep encrypted access tokens, the API must have the matching decryption material or use OpenIddict validation configured accordingly; alternatively, disable access-token encryption to issue plain signed JWT access tokens for easier interoperability. ([OpenIddict][11])

## 10. Migrate downstream clients

Your MVC clients can often keep almost the same `AddOpenIdConnect` setup, but move to code flow + PKCE:

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = "Cookies";
    options.DefaultChallengeScheme = "oidc";
})
.AddCookie("Cookies")
.AddOpenIdConnect("oidc", options =>
{
    options.Authority = "https://localhost:5001";

    options.ClientId = "mvc";
    options.ClientSecret = "replace-with-the-same-secret-you-seeded";

    options.ResponseType = OpenIdConnectResponseType.Code;
    options.UsePkce = true;

    options.SaveTokens = true;
    options.GetClaimsFromUserInfoEndpoint = true;

    options.Scope.Clear();
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");
    options.Scope.Add("roles");
    options.Scope.Add("api1");
    options.Scope.Add("offline_access");

    options.CallbackPath = "/signin-oidc";
    options.SignedOutCallbackPath = "/signout-callback-oidc";
});
```

For end-user interactive applications, prefer authorization code flow with PKCE. OpenIddict supports the standard OAuth/OIDC flows, but its own client stack refuses to negotiate legacy implicit flow for security reasons, and Microsoft’s ASP.NET Core OIDC guidance recommends code flow with PKCE for web UI authentication. ([OpenIddict][12])

## 11. Things that will not migrate cleanly

Existing IdentityServer4 **refresh tokens, authorization codes, device codes, and persisted grants** should be treated as non-portable. Plan for users to re-consent or reauthenticate after cutover.

Client secrets need attention. If your IdentityServer4 clients were in memory, seed raw secrets into OpenIddict and let OpenIddict hash them. If you only have persisted hashed secrets from IdentityServer4, the simplest production migration is to issue new secrets and coordinate client rollout.

Signing keys/certificates matter. If you can reuse your existing production signing certificate, API/client disruption is lower. If keys change, discovery metadata changes and old tokens will fail once the old authority is gone.

OpenIddict’s access-token encryption is a common “it works but my API cannot read the token” migration issue. Either use OpenIddict validation everywhere, share decryption credentials where appropriate, or call `DisableAccessTokenEncryption()` to issue signed JWT access tokens closer to what IdentityServer4 clients typically expect. ([OpenIddict][11])

## 12. Suggested cutover plan

First, deploy the OpenIddict authority in a staging environment with the same issuer URL shape and the same `/connect/*` endpoint paths. Next, seed one MVC client, one SPA/native client if applicable, one machine client, and one API scope. Then verify discovery at `/.well-known/openid-configuration`, login through local accounts, login through ADFS and WSO2, authorization-code callback, refresh token, logout, and API calls. Finally, migrate client registrations and secrets, shorten old refresh-token lifetimes before the cutover, and expect one forced login after switching from IdentityServer4 to OpenIddict.

[1]: https://www.nuget.org/packages/OpenIddict.AspNetCore "
        NuGet Gallery
        \| OpenIddict.AspNetCore 7.5.0
    "
[2]: https://documentation.openiddict.com/introduction "Introduction | OpenIddict"
[3]: https://documentation.openiddict.com/integrations/aspnet-core "ASP.NET Core integration | OpenIddict"
[4]: https://documentation.openiddict.com/guides/getting-started/creating-your-own-server-instance "Creating your own server instance | OpenIddict"
[5]: https://documentation.openiddict.com/integrations/entity-framework-core "Entity Framework Core integration | OpenIddict"
[6]: https://documentation.openiddict.com/configuration/application-permissions "Application permissions | OpenIddict"
[7]: https://documentation.openiddict.com/configuration/claim-destinations "Claim destinations | OpenIddict"
[8]: https://is.docs.wso2.com/en/6.0.0/guides/login/oidc-discovery/ "Discover OpenID Connect Provider - WSO2 Identity Server Documentation"
[9]: https://documentation.openiddict.com/integrations/web-providers "Web providers | OpenIddict"
[10]: https://documentation.openiddict.com/guides/getting-started/integrating-with-a-remote-server-instance "Integrating with a remote server instance | OpenIddict"
[11]: https://documentation.openiddict.com/configuration/token-formats "Token formats | OpenIddict"
[12]: https://documentation.openiddict.com/guides/choosing-the-right-flow.html "Choosing the right flow | OpenIddict"
