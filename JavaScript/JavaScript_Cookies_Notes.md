# JavaScript Cookies – Study Notes

## 1. What is a cookie?

A **cookie** is a small piece of data that a website asks the browser to store.

A cookie usually contains a name and value:

```text
username=Umesh
```

Cookies are commonly used for:
- Maintaining login sessions.
- Remembering user preferences.
- Supporting authentication between a browser and a server.

### Cookies vs localStorage vs sessionStorage

| Feature | Cookies | localStorage | sessionStorage |
|---|---|---|---|
| Storage location | Browser | Browser | Browser tab |
| Automatically sent with matching HTTP requests | Yes | No | No |
| JavaScript access | Usually, unless HttpOnly | Yes | Yes |
| Lifetime | Session or configured expiry | Until removed | Usually until tab session ends |
| Typical use | Sessions and server communication | Persistent client-side data | Temporary tab data |

---

## 2. Create a normal cookie using JavaScript

Use `document.cookie`:

```javascript
document.cookie = "username=Umesh; path=/";
```

- `username` is the cookie name.
- `Umesh` is the cookie value.
- `path=/` makes it available to requests throughout the website path.

Read cookies accessible to JavaScript:

```javascript
console.log(document.cookie);
```

Example output:

```text
username=Umesh
```

`document.cookie` returns a string containing accessible cookie name/value pairs. It does not show attributes such as expiry, path, Secure, or SameSite.

### Set a cookie with an expiry date

```javascript
const expiryDate = new Date();
expiryDate.setDate(expiryDate.getDate() + 7);

document.cookie =
    "username=Umesh; expires=" + expiryDate.toUTCString() + "; path=/";
```

This cookie expires in seven days.

### Set a cookie with Max-Age

```javascript
document.cookie = "username=Umesh; max-age=3600; path=/";
```

`max-age=3600` means the cookie expires after 3,600 seconds (one hour).

If both `Max-Age` and `Expires` are supplied, `Max-Age` takes precedence in modern browsers.

### Delete a cookie

To delete a cookie, set the same cookie name and matching path/domain scope with an expiry in the past:

```javascript
document.cookie =
    "username=; max-age=0; path=/";
```

The path and domain scope must match the cookie being deleted.

---

## 3. Cookie attributes

| Attribute | Meaning |
|---|---|
| `Expires` | Date/time when the cookie expires |
| `Max-Age` | Lifetime in seconds |
| `Path` | URL path for which the cookie is sent |
| `Domain` | Domain scope of the cookie |
| `Secure` | Cookie is sent only over secure HTTPS connections |
| `HttpOnly` | JavaScript cannot read or modify the cookie |
| `SameSite` | Controls whether cookies are sent in cross-site contexts |

### Path example

```javascript
document.cookie = "adminToken=ABC; path=/admin";
```

The cookie is sent for matching `/admin` paths, not unrelated paths such as `/shop`.

A cookie with `path=/` is available across the website's paths.

### Domain

The `Domain` attribute controls which hosts can receive the cookie. If omitted, the cookie is generally host-only.

A page cannot set a cookie for an unrelated domain.

---

## 4. SameSite: Strict, Lax, and None

SameSite controls whether a cookie is included in cross-site requests.

| Value | General behavior |
|---|---|
| `Strict` | Cookie is withheld in cross-site contexts |
| `Lax` | Cookie is allowed in same-site contexts and certain cross-site top-level navigations using safe methods such as GET |
| `None` | Allows cross-site cookie sending; must also use `Secure` |

### Set Strict

```javascript
document.cookie =
    "myCookie=value; path=/; SameSite=Strict";
```

### Set Lax

```javascript
document.cookie =
    "myCookie=value; path=/; SameSite=Lax";
```

### Set None

```javascript
document.cookie =
    "myCookie=value; path=/; SameSite=None; Secure";
```

`SameSite=None` requires `Secure`, which means HTTPS is needed for normal testing. Browser third-party-cookie policies can still block cross-site cookies.

### How to test SameSite

Do not test only by checking whether the cookie exists in DevTools. Test whether it is sent in a request.

A useful experiment:
1. Host Website A and Website B on genuinely different sites (different ports on `localhost` are different origins, but still the same site for SameSite).
2. Set the cookie on Website A.
3. From Website B, make a cross-site `fetch()` request to Website A with `credentials: "include"`.
4. Inspect the request in DevTools → Network → Headers.

For a cross-site `fetch` request, the general expected behavior is:
- Strict: not sent.
- Lax: not sent.
- None + Secure: may be sent if browser third-party-cookie policies allow it and CORS is correctly configured.

A top-level cross-site navigation using GET can send a Lax cookie. Strict is withheld in cross-site navigation.

---

## 5. HttpOnly cookies

An **HttpOnly cookie** is a cookie that JavaScript cannot access through `document.cookie`.

This is important for authentication cookies because it helps prevent client-side JavaScript from reading the cookie value.

### Important rule

JavaScript cannot create an HttpOnly cookie.

This does **not** work:

```javascript
document.cookie = "authToken=ABC; HttpOnly";
```

The browser ignores the HttpOnly attribute when it is set through `document.cookie`.

The server must create the cookie using the HTTP `Set-Cookie` response header.

### Create an HttpOnly cookie in ASP.NET Core (.NET 8)

```csharp
app.MapGet("/api/cookie/set", (HttpContext context) =>
{
    context.Response.Cookies.Append("MyAuthCookie", "User123",
        new CookieOptions
        {
            HttpOnly = true,
            Secure = context.Request.IsHttps,
            SameSite = SameSiteMode.Lax,
            Path = "/",
            Expires = DateTimeOffset.UtcNow.AddMinutes(30)
        });

    return Results.Ok(new
    {
        Message = "HttpOnly cookie created successfully"
    });
});
```

The server responds with a `Set-Cookie` header. The browser stores the cookie.

### Read the cookie on the server

```csharp
app.MapGet("/api/cookie/check", (HttpContext context) =>
{
    var cookieValue = context.Request.Cookies["MyAuthCookie"];

    return Results.Ok(new
    {
        CookieReceived = cookieValue != null,
        CookieValue = cookieValue
    });
});
```

The browser automatically attaches matching cookies to requests. The server reads the incoming cookie from `Request.Cookies`.

### Delete the HttpOnly cookie on the server

```csharp
app.MapGet("/api/cookie/delete", (HttpContext context) =>
{
    context.Response.Cookies.Delete("MyAuthCookie",
        new CookieOptions
        {
            Path = "/",
            Secure = context.Request.IsHttps,
            SameSite = SameSiteMode.Lax
        });

    return Results.Ok(new { Message = "Cookie deletion requested" });
});
```

The deletion must use the same cookie name and matching path/domain scope.

---

## 6. How does the browser automatically send cookies?

This is one of the most important cookie concepts.

### First request: Server sets the cookie

Browser sends:

```http
GET /api/cookie/set HTTP/1.1
```

Server responds:

```http
HTTP/1.1 200 OK
Set-Cookie: MyAuthCookie=User123; Path=/; HttpOnly; SameSite=Lax
```

The browser stores the cookie.

### Second request: Browser sends the cookie

Browser sends:

```http
GET /api/cookie/check HTTP/1.1
Cookie: MyAuthCookie=User123
```

The browser automatically attaches the cookie when its domain, path, security, SameSite, and other rules permit it.

The JavaScript code does not manually add the Cookie header.

### JavaScript fetch example

```javascript
const response = await fetch("/api/cookie/check", {
    method: "GET",
    credentials: "include"
});

const result = await response.json();
console.log(result);
```

`credentials: "include"` allows credentials to be included for cross-origin requests too, subject to browser cookie rules and CORS. For same-origin fetch, the default credentials mode is `same-origin`, so it is not necessary to specify `include`.

---

## 7. How to inspect cookies in Chrome

1. Open the website.
2. Press F12.
3. Open the Application tab.
4. Expand Storage.
5. Select Cookies.
6. Select your website's origin.

Useful columns include:
- Name
- Value
- Domain
- Path
- Expires / Max-Age
- HttpOnly
- Secure
- SameSite

### How to verify automatic sending

1. Set the cookie.
2. Open DevTools → Network.
3. Click the button that sends the API request.
4. Select the API request.
5. Open Headers.
6. Inspect Request Headers and find `Cookie`.

For an HttpOnly cookie, you can see it in DevTools, even though JavaScript cannot read it.

---

## 8. Common mistakes and troubleshooting

### Error: `Unexpected token '<'`

Example:

```text
Uncaught (in promise) SyntaxError:
Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

Meaning: JavaScript tried to parse HTML as JSON.

For example:

```javascript
const response = await fetch("/api/cookie/set");
const result = await response.json();
```

If the URL returns an HTML page instead of JSON, `response.json()` throws this error.

Troubleshoot:
1. Open DevTools → Network.
2. Select the request.
3. Check Request URL and Status Code.
4. Check Response and Content-Type.
5. Confirm the request reaches the correct API endpoint and port.
6. Make sure frontend fallback routing is not returning `index.html` for an API URL.

### `file://` versus localhost

Do not rely on cookies when opening a page directly using `file://`. Use a local HTTP server such as VS Code Live Server, or serve the page from ASP.NET Core.

### Different ports

`http://localhost:5500` and `http://localhost:7001` are different origins. They are generally the same site for SameSite purposes, but cross-origin fetch needs appropriate CORS configuration.

For cross-origin requests:
- Use `credentials: "include"` in fetch.
- Configure the API with a specific allowed origin.
- Enable `AllowCredentials()`.
- Do not combine credentialed CORS with `AllowAnyOrigin()`.

Example:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy.WithOrigins("http://localhost:5500")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

app.UseCors("FrontendPolicy");
```

The frontend origin must exactly match the actual origin.

---

## 9. Important interview questions

**Q1. What is a cookie?**

A cookie is a small piece of data stored by the browser, commonly used for session management, authentication, and user preferences.

**Q2. What is the difference between localStorage and cookies?**

Cookies can automatically be sent with matching HTTP requests. localStorage data is not automatically sent to the server.

**Q3. What is HttpOnly?**

HttpOnly is a cookie attribute that prevents JavaScript from accessing the cookie through APIs such as `document.cookie`.

**Q4. Can JavaScript create an HttpOnly cookie?**

No. The server must set it using the `Set-Cookie` response header.

**Q5. How does the browser send cookies automatically?**

The browser checks the cookie's domain, path, expiry, Secure, and SameSite rules and attaches eligible cookies to matching requests.

**Q6. What is SameSite?**

SameSite controls when cookies are sent in cross-site contexts. Its values are Strict, Lax, and None.

**Q7. What is the difference between Expires and Max-Age?**

Expires specifies an expiry date/time, whereas Max-Age specifies the lifetime in seconds.

**Q8. Can JavaScript delete an HttpOnly cookie?**

No. JavaScript cannot access it. The server can expire it by sending an appropriate Set-Cookie response with matching scope.

---

## 10. Practice checklist

- [ ] Create a normal cookie using JavaScript.
- [ ] Read a cookie using `document.cookie`.
- [ ] Set an expiry using `Expires`.
- [ ] Set a lifetime using `Max-Age`.
- [ ] Set a cookie with a specific `Path`.
- [ ] Test SameSite Strict.
- [ ] Test SameSite Lax.
- [ ] Test SameSite None over HTTPS.
- [ ] Create an HttpOnly cookie using .NET 8.
- [ ] Verify that JavaScript cannot read it.
- [ ] Send an API request and inspect the automatically attached Cookie header.
- [ ] Delete the HttpOnly cookie using the API.

## Quick revision

| Concept | Remember |
|---|---|
| `document.cookie` | Read/write JavaScript-accessible cookies |
| `Expires` | Expiry date |
| `Max-Age` | Lifetime in seconds |
| `Path` | URL path scope |
| `Secure` | HTTPS only |
| `HttpOnly` | Not accessible to JavaScript |
| `SameSite=Strict` | Restrictive cross-site behavior |
| `SameSite=Lax` | Allows certain cross-site top-level navigations |
| `SameSite=None` | Allows cross-site use, requires Secure |
| `Set-Cookie` | Server tells browser to store/update a cookie |
| `Cookie` | Browser sends cookie data to server |
| `Request.Cookies` | ASP.NET Core reads incoming cookies |
