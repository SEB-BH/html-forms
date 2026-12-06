<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Form Actions and Methods</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use action and method to send a request to an Express route.

## The form element

Add the following under the heading in `views/home.ejs`:

```html
<form action="https://www.google.com" method="GET">
  <button type="submit">Visit Google</button>
</form>
```

Click the button. Is this similar to typing Google's URL into your browser?

Open Developer Tools → Network. Turn on **Preserve log** and submit again. Look at the request URL and request method. You may also see a redirect from Google.

- `action` tells the browser **where** to send the request.
- `method` tells the browser **which HTTP method** to use.

## Send a request to our own server

Change the form:

```html
<form action="/form-submits-here" method="GET">
  <button type="submit">Submit</button>
</form>
```

Submit it. Why do we get `Cannot GET /form-submits-here`?

Add a route in `server.js`:

```javascript
app.get('/form-submits-here', (req, res) => {
  res.send('You made a GET request')
})
```

Restart and try again. Now change the form's method to `POST`. What happens?

🎓 **You Do:** Without changing the form again, make the server respond with `You made a POST request` when you submit it. Keep your GET route, too.

![The same action can match a GET route or a POST route depending on the form method.](./assets/action-method.png)

*AI-generated diagram.*

| Method | Common use | Where form data goes |
| ------ | ---------- | -------------------- |
| `GET` | Search or request information | URL query string |
| `POST` | Submit information for processing | Request body |

If you leave out `method`, the browser uses GET. If you leave out `action`, the browser submits to the current page's URL.

> 💡 HTML forms send GET or POST requests to a server. We will learn how to handle updates and deletes in the Fruits lesson.

🎓 **Predict:** Which route runs if you type `http://localhost:3000/form-submits-here` into your browser? What if you submit our POST form?
