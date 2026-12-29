## Which File Runs First in IIS
There is no single file that always runs first in IIS. It depends on the
application type and request.

-   `web.config` is a configuration file. IIS reads it to learn how
    requests should be handled.

-   `index.html` is commonly served when a user requests the website
    root (`/`), if configured as a Default Document.

-   For ASP.NET Core, the ASP.NET Core Module uses IIS configuration
    (usually in `web.config`) to start the compiled application,
    typically a `.dll`.

-   For Angular and React production builds, IIS usually serves the
    generated `index.html`; the browser then loads JavaScript and CSS
    assets.

## Static HTML website

When a user requests `http://localhost:8080/`:

1.  The request reaches IIS.
2.  IIS checks the Default Document configuration.
3.  IIS looks for a matching file in the configured order.
4.  If `index.html` is configured and exists, IIS serves it.
5.  The browser loads referenced CSS, JavaScript and images.

If the default file is named `rrr.html`, add it to the Default Document
list.

## ASP.NET Core application

1.  IIS receives the HTTP request.
2.  IIS uses its configuration, including `web.config`.
3.  The ASP.NET Core Module starts or connects to the application
    according to the hosting model.
4.  The compiled .NET application runs. Its startup code is typically
    defined in `Program.cs` and compiled into the DLL.
5.  The application processes the request and returns a response.

IIS does not execute `Program.cs` as a source file. It runs the compiled
application.

## Angular and React
IIS points to the generated output folder and serves its static files.
The browser loads `index.html` and its assets. For client-side routes
such as `/about`, configure a suitable URL Rewrite fallback to
`index.html`.