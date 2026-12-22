# .Net Project

# Angular Project 

## 1. Add the maintenance HTML file

0. use middleware `app.UseStaticFiles()` to access wwwroot folder
1. put static file in /wwwroot. Ex: `AnotherFile.html`
 - now the file directly access by browser http://localhost:83/AnotherFile.html
2. do the setting in web. config

put the rewrite rule inside the same <system.webServer> section.
```xml
 <rewrite>
        <rules>
          <rule name="Maintenance Mode" stopProcessing="true">
            <match url="^$" />
            <action type="Rewrite" url="gggg.html" />
          </rule>
        </rules>
      </rewrite>
```

## 2. Install IIS URL Rewrite

The URL Rewrite feature is not included in every IIS installation.

1. Download and install **IIS URL Rewrite Module 2** from Microsoft's IIS website:
   <https://www.iis.net/downloads/microsoft/url-rewrite>
2. Close and reopen IIS Manager.
3. Select the server or website and check that **URL Rewrite** appears in Features View.
4. You can also select the server and open **Modules** to look for `RewriteModule`.


## Important:

- There must be only one applicable `<system.webServer>` section at this configuration level. Put the rewrite rule inside the existing section.
- Do not put `<rewrite>` directly under `<location>` or `<configuration>`.
- Do not add a second `<system.webServer>` section alongside the existing one.
- Keep the XML declaration (`<?xml ...?>`) at the very beginning of the file.
- The example retains the API DLL name used in this setup. If your published application has a different DLL name, keep your original `arguments` value.
- The rewrite rule above matches only the homepage (`/`). It does not redirect every URL.

## 5. Test the result

| URL | Expected result |
|---|---|
| `http://localhost:83/` | Displays `gggg.html` |
| `http://localhost:83/gggg.html` | Opens the maintenance HTML directly |
| `http://localhost:83/api/...` | Continues to reach the API |

The browser address stays at `/` when the homepage is internally rewritten. This is different from an HTTP redirect.

If you see HTTP Error 500.19:

1. Check that URL Rewrite Module 2 is installed.
2. Check that the XML is well-formed.
3. Check that `<rewrite>` is inside `<system.webServer>`.

## 6. Turn maintenance mode off

When maintenance is complete:

1. Open the published `web.config`.
2. Remove only the `MaintenanceMode` `<rewrite>` section added above.
3. Save the file.
4. Test the homepage and API again.

IIS normally detects a `web.config` change automatically. If needed, recycle the site's application pool.

No `Program.cs` change, rebuild, or republishing is needed for this configuration-only change.

## 7. Important scope and limitations

This rule matches only the homepage. Other paths, including API endpoints, continue to work.

If you need to make **all API endpoints unavailable** during maintenance, this homepage-only rule is not sufficient. A separate, carefully tested maintenance rule or server-level approach is needed.

Keep a backup of the original published `web.config` so you can restore the previous configuration quickly.

---