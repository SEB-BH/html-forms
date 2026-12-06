<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Receiving Form Data</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to access form data using the name attribute and req.body.

## Add a field to our form

Update the form in `home.ejs`:

```html
<form action="/form-submits-here" method="POST">
  <label for="name">Name:</label>
  <input type="text" name="name" id="name">
  <button type="submit">Submit</button>
</form>
```

Replace your POST route with:

```javascript
app.post('/form-submits-here', (req, res) => {
  console.log(req.body)
  res.send('Form submitted')
})
```

Submit a name and check your **terminal**. Do you see the data you expected?

## Add middleware

By default, a standard POST form sends data in a format called URL-encoded data. For example, `name=Fatima+Ali`.

Express needs to parse this data so that we can work with it as a JavaScript object.

Add this line near the top of `server.js`, before your routes:

```javascript
app.use(express.urlencoded({ extended: false }))
```

This is **middleware**: code that can run before a route handler. For now, think of `app.use()` as a way to add functionality to Express. `express.urlencoded()` reads the encoded form data, and `extended: false` is suitable for our simple fields.

Restart the server and submit the form again. You should see an object like this in your terminal:

```javascript
{ name: 'Fatima Ali' }
```

![A form sends URL-encoded data and Express parses it into req.body.](./assets/form-to-body.png)

*AI-generated diagram.*

`req.body` is where Express makes the parsed request body available. We can access its properties just like any other JavaScript object:

```javascript
console.log(req.body.name)
```

We can also send it back to the browser. Replace `res.send('Form submitted')` with:

```javascript
res.send(req.body)
```

Express converts the object to JSON in the response. **JSON is a text format, not a JavaScript object.** Our HTML form sends URL-encoded data, not JSON. Later, when a client sends JSON, we can use `express.json()` to parse it instead. We don't need that middleware today.

## The importance of `name`

Add the following fields inside your form, before the button:

```html
<label for="email">Email:</label>
<input type="email" id="email" placeholder="name@example.com">

<label for="message">Message:</label>
<textarea id="message" name="message"></textarea>
```

Fill out all the fields and submit. Why is the email missing from `req.body`?

The `name` attribute becomes the key of the submitted data. The value entered by the user becomes the value.

| Attribute | Purpose |
| --------- | ------- |
| `id` | Identifies the HTML element (for example, for a label or CSS) |
| `name` | Provides the key used in the submitted form data |
| `value` | Sets the initial value of an input; its current value is submitted |
| `placeholder` | Displays a hint; it is not a submitted value |

🎓 **You Do:** Fix the missing email and add a subject field. Submit the form and check that all four fields appear in `req.body`. Try changing one `name` and predict what changes in the object.

## GET vs POST: where is my data?

Temporarily change the form to use GET. Submit it and inspect the URL. Our GET route still sends a simple message.

🎓 **You Do:** Modify the GET route to send the submitted data back to the browser. Which property of `req` should you use? Check that it works, then change the form back to POST.

| Express property | Where the data comes from |
| ---------------- | ------------------------- |
| `req.params` | A named part of the route path, such as `/users/:id` |
| `req.query` | The query string, such as `?city=Manama` |
| `req.body` | The parsed request body, such as a POST form submission |
