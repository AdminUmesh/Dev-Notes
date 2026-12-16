# Most Used

### Make a Field Required:

```html
<label for="username">Username:</label>
<input type="text" id="username" name="username" required>
```

### Show Hint in Input Field:

You can use the `placeholder` attribute to show a hint inside an input field. Here's an example:

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" placeholder="Enter your email address">
```

### Set Comment Field Max Value:

If by "comment field" you mean a textarea, you can use the `maxlength` attribute to set the maximum number of characters. Here's an example:

```html
<label for="comment">Comment:</label>
<textarea id="comment" name="comment" maxlength="200"></textarea>
```
