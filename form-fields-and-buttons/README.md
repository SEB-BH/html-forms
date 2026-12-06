<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Form Fields and Buttons</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to choose different form controls and predict the data they submit.

## Common form fields

Use the following examples as a reference when building forms. You do not need to add every field to our contact form.

| Field | Example | Purpose |
| ----- | ------- | ------- |
| Text | `<input type="text" name="name">` | Short text |
| Email | `<input type="email" name="email">` | Email address |
| Number | `<input type="number" name="quantity">` | Numeric input |
| Telephone | `<input type="tel" name="phone">` | Phone number |
| Date | `<input type="date" name="date">` | Date selection |
| Password | `<input type="password" name="password">` | Hide typed characters |
| Textarea | `<textarea name="message"></textarea>` | Longer text |

> 💡 Standard form values usually arrive as strings, even when we use a number input. Do not use real passwords or personal data in our practice forms.

## Dropdown menus

Add a dropdown to your contact form:

```html
<label for="reason">I'm contacting about:</label>
<select name="reason" id="reason">
  <option value="job">A job opportunity</option>
  <option value="partnership">A partnership</option>
  <option value="support">Technical support</option>
</select>
```

The user sees `Technical support`, but the server receives `support` if that option is selected.

## Checkboxes and radio buttons

A checkbox lets the user turn an option on or off.

```html
<label>
  <input type="checkbox" name="subscribe">
  Subscribe to updates
</label>
```

Radio buttons with the same `name` let the user choose one option from a group:

```html
<p>Preferred contact method:</p>
<label>
  <input type="radio" name="contactMethod" value="email">
  Email
</label>
<label>
  <input type="radio" name="contactMethod" value="phone">
  Phone
</label>
```

## Buttons

```html
<button type="submit">Submit</button>
<button type="reset">Reset</button>
<button type="button">Other action</button>
```

- `submit` submits the form.
- `reset` returns fields to their initial values.
- `button` has no built-in action; JavaScript can give it one.

> 💡 A button inside a form defaults to `submit`. Specify the type to avoid accidental submissions.

## 🎓 You Do

Add a checkbox, a radio group and a reset button to the contact form using the examples above as a reference. You may choose your own labels and names.

Submit the form several times. Change the dropdown and radio selections and try the checkbox both checked and unchecked. Compare the objects you receive. What changes? Does every field always appear?

Finally, try the reset button. Does it send a request to your server?

We will use what we observed about checkboxes later in the Fruits lesson.
