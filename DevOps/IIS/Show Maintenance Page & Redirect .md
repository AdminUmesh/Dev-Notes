# Maintenance Page on IIS

Show a static maintenance page on the homepage of a site hosted in IIS, using a URL Rewrite rule in `web.config`.

**Names used in these notes** (replace with your own):

| Item | Value |
|---|---|
| Site URL | `http://localhost:83/` |
| Maintenance file | `gggg.html` |
| Rewrite rule name | `MaintenanceMode` |
| API DLL | `YourApi.dll` |

---

## .NET Project

### 1. Add the maintenance HTML file

1. Make sure `Program.cs` has the static files middleware, so files in `wwwroot` can be served:

   ```csharp
   app.UseStaticFiles();
   ```

   If you have to add this line, rebuild and republish once.

2. Put the static file in the published `wwwroot` folder:

   ```text
   wwwroot/gggg.html
   ```

3. Check that it opens directly in the browser: <http://localhost:83/gggg.html>

### 2. Install IIS URL Rewrite

URL Rewrite is not included in every IIS installation. Install it **before** adding the rule, otherwise IIS returns HTTP Error 500.19.

1. Download and install **IIS URL Rewrite Module 2**:
   <https://www.iis.net/downloads/microsoft/url-rewrite>
2. Close and reopen IIS Manager.
3. Select the server or website and check that **URL Rewrite** appears in Features View.
4. You can also select the server and open **Modules** to look for `RewriteModule`.

### 3. Add the rewrite rule to `web.config`

Back up the published `web.config` first.

Add this inside the **existing** `<system.webServer>` section:

```xml
<rewrite>
  <rules>
    <rule name="MaintenanceMode" stopProcessing="true">
      <match url="^$" />
      <action type="Rewrite" url="gggg.html" />
    </rule>
  </rules>
</rewrite>
```

Example of the full file, showing where it goes:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
      <rewrite>
        <rules>
          <rule name="MaintenanceMode" stopProcessing="true">
            <match url="^$" />
            <action type="Rewrite" url="gggg.html" />
          </rule>
        </rules>
      </rewrite>
      <handlers>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" arguments=".\YourApi.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```

> Keep your own `<handlers>` and `<aspNetCore>` values, especially the DLL name in `arguments`. Add only the `<rewrite>` block.

### Important

- Put the rule in the existing `<system.webServer>` section. Do not add a second one alongside it.
- Do not put `<rewrite>` directly under `<location>` or `<configuration>`.
- Keep the XML declaration (`<?xml ...?>`) at the very beginning of the file.
- Republishing can overwrite `web.config`, so check that the rule is still there afterwards.

### 4. Test the result

| URL | Expected result |
|---|---|
| `http://localhost:83/` | Displays `gggg.html` |
| `http://localhost:83/gggg.html` | Opens the maintenance HTML directly |
| `http://localhost:83/api/...` | Continues to reach the API |

The browser address stays at `/` because this is an internal rewrite, not an HTTP redirect.

### If you see HTTP Error 500.19

1. Check that URL Rewrite Module 2 is installed.
2. Check that the XML is well-formed.
3. Check that `<rewrite>` is inside `<system.webServer>`.

### If you see 404 for `gggg.html`

1. Check that the file is in the **published** `wwwroot` folder.
2. Check that `app.UseStaticFiles()` is in `Program.cs` and that version is deployed.

### 5. Turn maintenance mode off

1. Open the published `web.config`.
2. Remove the `MaintenanceMode` rule. If it is the only rule, remove the whole `<rewrite>` section.
3. Save the file.
4. Test the homepage and API again.

IIS normally detects a `web.config` change automatically. If needed, recycle the site's application pool.

Turning the rule on or off needs no `Program.cs` change, rebuild, or republish.

### 6. Scope and limitations

- The rule matches only the homepage (`/`). Other paths, including API endpoints, continue to work.
- The application must be running, because ASP.NET Core serves the file from `wwwroot`.

### To take the whole application offline, including the API

Put a file named exactly `app_offline.htm` in the root of the published folder, next to `web.config` (not in `wwwroot`). The ASP.NET Core Module then stops the app and returns that page for every request. Delete the file to bring the app back on the next request.

This does not need URL Rewrite.

---

## Angular Project

1. Add a redirect .html file in published root file 
2. select website ->> Default document ->> Add fileName.html ->> move it on top

# Redirect to anothor URL
2. Select the first website (Redirect from).
3. Open HTTP Redirect.
4. Configure:
  - select Redirect request to this destination (and inter url `(redirect to)`)
  - check Redirect all request to exact destionation
  - status code (302)
  - Then Apply