<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Form Validation</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to distinguish client-side validation from server-side validation.

**Validation** means checking that data meets our requirements.

## Client-side validation

The browser can validate a form before submitting it. For example, add `required` to the name and email inputs and add a maximum length to the message:

```html
<input type="text" name="name" id="name" required>
<input type="email" name="email" id="email" required>
<textarea name="message" id="message" maxlength="100" required></textarea>
```

Try submitting an empty form. Open the Network tab: did the browser send a request to Express?

| Attribute | Purpose |
| --------- | ------- |
| `required` | A value must be provided |
| `minlength` / `maxlength` | Minimum / maximum text length |
| `min` / `max` | Minimum / maximum numeric value |
| `type="email"` | Checks basic email formatting when a value is entered |

## Server-side validation

Can we trust the browser to enforce our rules?

In Developer Tools → Elements, inspect the name input and remove its `required` attribute. Complete the other required fields and submit an empty name. The server receives the request even though the original HTML said the name was required.

Add a simple check to your POST route:

```javascript
app.post('/form-submits-here', (req, res) => {
  console.log(req.body)

  if (!req.body.name) {
    return res.status(400).send('Name is required')
  }

  res.send(req.body)
})
```

Here, `400` means Bad Request. `return` stops the handler so it does not send a second response. This example checks for a missing or empty name; a real application needs further checks of incoming values.

Restart the server. Remove `required` again in Developer Tools if necessary, then try submitting an empty name. Which part of our application stops the request now?

## One repository, two environments

Even though our HTML, EJS, CSS and server code are in one project, they do not all run in the same place.

![Node runs server.js and renders EJS; the browser receives HTML and CSS, validates the form and sends a request.](./assets/client-server-validation.png)

*AI-generated diagram.*

| Client (browser) | Server (Node.js / Express) |
| ---------------- | ------------------------- |
| Displays HTML and CSS | Runs `server.js` and renders EJS |
| Checks HTML validation attributes | Checks submitted values using `req.body` |
| Shows errors before a request is sent | Can reject a request after receiving it |

> 💡 Client-side validation helps users. Server-side validation protects our application's rules. We need both because users can bypass client-side validation.

🎓 **You Do:** Require a message in the browser and on the server. Test an invalid submission normally, then bypass the browser's check using Developer Tools. Make sure the server still rejects the empty message. Explain how the Network tab and terminal show where each check happened.
