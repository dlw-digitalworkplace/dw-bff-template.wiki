# BFF Starter Template

This is a starter application for a Backend-for-Frontend (BFF) architecture. It provides a foundation for building a BFF that serves as an intermediary between frontend applications and backend services. This template includes:
- A front-end react application (using vite.js)
- A BFF application with cookie authentication
- A Web API that is OAuth2 authenticated

The code base itself is pretty straight forward and extended from the default `React and ASP.NET Core` Visual Studio template. When running the sample it will authenticate the user, and make a sample `Weather` API call.

## About the code
This section explains the different parts of the template code base.

### BFF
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
