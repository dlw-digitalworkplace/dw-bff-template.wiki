# BFF Starter Template

This is a starter application for a Backend-for-Frontend (BFF) architecture. It provides a foundation for building a BFF that serves as an intermediary between frontend applications and backend services. This template includes:
- A front-end react application (using vite.js)
- A BFF application with cookie authentication
- A Web API that is OAuth2 authenticated

The code base itself is pretty straight forward and extended from the default `React and ASP.NET Core` Visual Studio template. When running the sample it will authenticate the user, and make a sample `Weather` API call.

## The BFF

### Setup
The solution contains a `.BFF` project which contains the basic BFF setup. It is a pretty straight forward setup
In the `Program.cs`, the basic setup is done (see code block below)
* It uses the `.AddControllers` for the basic MVC services setup of Web APIs
* It configures swagger for OpenAPI definitions and easy testing
* It adds cookie authentication (which is implemented in the `DLW.BFF.Template.Core` extension method

```C#
// Create the Web Application builder and add the required services
var builder = WebApplication.CreateBuilder(args);

// Add the API controllers
builder.Services.AddControllers();

// Add the Swagger services
builder.Services.AddSwagger(builder.Configuration, typeof(Program).Assembly.GetName().Name, "/microsoftidentity/account/signin");

// Add authentication services
builder.Services.AddCookieAuthentication(builder.Configuration);
```
This BFF contains 2 controllers:
1. A sample `WeatherController` which will call the 'real' downstream API (see later section)
2. An anonymous `UserController` to identify if a user is authenticated or not

### Calling the downstream API
Calling the OAuth2 secured downstream API is handled in the `WeatherController`. To setup the downstream calling, some setup is needed within the Authentication setup. This is done in the `AddCookieAuthentication` extension method.
1. First the `EnableTokenAcquisitionToCallDownstreamApi()` method needs to be called
2. The `AddDownstreamApi()` method enables dependency injection of the Downstream API. In this case only one downstream API is defined called `DownstreamAPI` (Multiple are possible however)
3. A memory cache is defined for the downstream API tokens for performance.

```C#
services
    .AddMicrosoftIdentityWebAppAuthentication(configuration)
    .EnableTokenAcquisitionToCallDownstreamApi()
    .AddDownstreamApi("DownstreamAPI", configuration.GetSection("DownstreamAPI"))
    .AddInMemoryTokenCaches();
```

With this setup it is possible to call the Downstream API using the IDownstreamAPI interface.
In the `WeatherController`, the IDownstreamAPI is injected and then used inthe `/get` endpoint.
It uses the `CallApiForUserAsync()` method to actually call the downtream api. Token management and authentication is all handled by the framework. 
The method defines some options for the method type and URL to be used. 

```C#
[ApiController]
[Authorize]
[Route("api/[controller]")]
public class WeatherController : ControllerBase
{
    private readonly IDownstreamApi _downstreamApi;

    public WeatherController(IDownstreamApi downstreamApi)
    {
        _downstreamApi = downstreamApi;
    }

    [HttpGet]
    public async Task<IActionResult> Get()
    {
        var data = await _downstreamApi.CallApiForUserAsync<string[]>(
            "DownstreamAPI",
            options => { 
                options.HttpMethod = "GET";
                options.RelativePath = "api/WeatherForecast";
            }
        );
        return Ok(data);
    }
}
```

## The OAuth API
The OAuth2 authenticated API uses an even more easy setup (and is similar to the BFF). It uses OAuth2 bearer authentication which is configured in the `Program.cs` (via an extension method in the `DLW.BFF.Template.Core` project). This project uses only sample controller which returns some sample weater data. 

```C#
// Create the Web Application builder and add the required services
var builder = WebApplication.CreateBuilder(args);

// Add the API controllers
builder.Services.AddControllers();

// Add the Swagger services
builder.Services.AddSwagger(builder.Configuration, typeof(Program).Assembly.GetName().Name);

// Add services to the container.
builder.Services.AddOAuthTokenAuthentication(builder.Configuration);
```

## The Front-End
The front-end application is a React + Typescript application (using vite.js). The most important part here is the setup in the `vite.config.ts` file.
As you can see in the server config, there are some rules to override the page routing so that all call to the API and Sign-in end-point are directed at the BFF. 

```TypeScript
export default defineConfig({
    plugins: [plugin()],
    resolve: {
        alias: {
            "@": fileURLToPath(new URL("./src", import.meta.url))
        }
    },
    server: {
        proxy: {
            "^/api": {
                target,
                secure: false
            },
            "^/microsoftidentity": {
                target,
                secure: false
            },
            "^/signin-oidc": {
                target,
                secure: false
            }
        },
        port: 57943,
        https: {
            key: fs.readFileSync(keyFilePath),
            cert: fs.readFileSync(certFilePath),
        }
    }
})
```

Next to that, when the App is loaded, an API call to the BFF is made to check if a user is authenticated or not. If not, the user is redirected to the `microsoftidentity/account/signin` page (which is provided by the `AddMicrosoftIdentityUI()` extension method in the BFF). 
```TypeScript
  // Check if the user is authenticated
  React.useEffect(() => {
      // Self-invoking async function to check if the user is authenticated
      (async () => {
          try {
            const response = await fetch("/api/user");
            if (!response.ok) {
              throw new Error(`HTTP error! status: ${response.status}`);
            }
            const user: SessionUser = await response.json();
            setSessionUser(user);
            setIsLoading(false);
          } catch (error) {
              setLoadingError((error as Error).message);
              setIsLoading(false);
          }
      })();
  }, []);

  // some more code
  
  // Redirect the user to the login page if they are not authenticated
  if (sessionUser.isAuthenticated) {
    return <Weather sessionUser={sessionUser} />;
  } else {
    window.location.href = "microsoftidentity/account/signin?redirectUrl=" + window.location.pathname;
  }
```

## Running the sample
To run the sample, you will first need to do some configuration, starting with an APP registration. When creating the app registration, make sure to do the following:
* Under Authentication, make sure you have a Web platform configured with the following redirect URLs
   * https://localhost:7057/signin-oidc
   * https://localhost:7289/swagger/oauth2-redirect.html --> only needed if you want to test the API with Swagger
* Under Authentication, make sure you have ID tokens enabled (And also Access token if you want to test the API with Swagger)
* Under the Expose an API, make sure you have an `access_as_user` scopre defined.

When you have this app registration, fill in the details in you user secrets (in Visual Studio, right click the API or BFF project and select `Manage user secrets`. Fill in the following details.

```JSON
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "YOUR_TENANT_ID",
    "ClientId": "YOUR_CLIENT_ID",
    "Scopes": "access_as_user",
    "Audience": "api://YOUR_CLIENT_ID",
    "Domain": "YOUR_TENANT_NAME.onmicrosoft.com",
    "CallbackPath": "/signin-oidc",
    "SignedOutCallbackPath": "/signout-callback-oidc",
    "ClientCertificates": [
      {
        "SourceType": "StoreWithThumbprint",
        "CertificateStorePath": "CurrentUser/My",
        "CertificateThumbprint": "YOUR_CERTIFICATE_THUMBPRINT" // Or you can use secret as well
      }
    ]
  },
  "DownstreamAPI": {
    "BaseUrl": "https://localhost:7289",
    "Scopes": [ "api://YOUR_CLIENT_ID/access_as_user" ]
  }
}
```
When these user secrets are filled in correctly, you can hit F5 in visual studio, to run the application. The following will happen:
* If it is the first time, all the front-end packages will be installed (using npm)
* The BFF swagger will open in the browser
* The API swagger will open in the browser
* The `npm run dev` command will be started in a terminal (you can find the URL of the fron-end there)
