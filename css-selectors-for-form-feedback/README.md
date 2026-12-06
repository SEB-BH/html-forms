<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">CSS Selectors for Form Feedback</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use CSS pseudo-classes to provide form feedback.

CSS can style form controls based on their current state. We do not need JavaScript for this.

Add the following to `public/style.css`:

```css
input:focus,
textarea:focus,
select:focus {
  outline: 2px solid royalblue;
}

input:focus:invalid,
textarea:focus:invalid {
  border: 2px solid crimson;
}

input:focus:valid,
textarea:focus:valid {
  border: 2px solid seagreen;
}
```

Click the email field and try typing an invalid and then a valid email. What changes?

| Selector | Selects |
| -------- | ------- |
| `:focus` | A field that currently has focus |
| `:valid` | A field that passes the browser's validation rules |
| `:invalid` | A field that fails the browser's validation rules |
| `:required` | A required field |
| `:checked` | A selected checkbox or radio button |
| `:disabled` | A disabled field |

These selectors describe browser states, not whether the server has accepted the data. An optional empty field may be valid.

🎓 **You Do:** Add a style for required inputs and a hover style for your submit button. Try adding a style for checked radio buttons or checkboxes. Keep the focus outline visible.
