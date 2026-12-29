1.  In IIS Manager, expand the computer name.
2.  Right-click **Sites**.
3.  Select **Add Website**.
4.  Use these example settings:

  Setting         Value
  --------------- ---------------------------------
  Site name       MyFirstWebsite
  Physical path   `C:\MyFirstWebsite`
  Type            `http`
  IP address      All Unassigned
  Port            `8080`
  Host name       Leave empty for this local test

5.  Click OK.

Make sure the port is not already in use.

## Test the website

**Open:**

``` text
http://localhost:8080
```

IIS should serve `index.html` if it is configured as a Default Document.

**You can also request the file directly:**

``` text
http://localhost:8080/index.html
```

## What if root file name is not as index.html

When a user requests the website root (`/`), IIS checks its **Default
Document** list to decide which file to serve.

To inspect it:

1.  Select your website in IIS Manager.
2.  Open **Default Document**.
3.  Check the configured filenames and their order.
4.  Add a filename if necessary, and move it to the preferred position.

For example, if you rename `index.html` to `rrr.html`, add `rrr.html` to
the Default Document list. Otherwise, the root URL may not find a
default page.

You can still open the file directly:

``` text
http://localhost:8080/rrr.html
```