<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to set up an Express application with EJS and a shared navbar.

We will build a contact form and then add more forms to the same application.

## Set up the application

Navigate to your lectures directory in Git Bash or your terminal.

```bash
cd ~/code/ga/lectures
mkdir html-forms
cd html-forms
```

Initialize a node project and install necessary packages:

```bash
npm init -y
npm install express ejs
```

Create necessary directories and files:

```bash
mkdir -p views/partials
touch server.js views/contact.ejs views/home.ejs views/partials/navbar.ejs
code .
```

Add the following starter code to `server.js`:

```javascript
const express = require('express')
const app = express()

app.get('/', (req, res) => {
  res.render('home.ejs')
})

app.get('/contact', (req, res) => {
  res.render('contact.ejs')
})

app.listen(3000, () => {
  console.log('Listening on port 3000')
})
```

## Review: navbar partial

We've already learned how to use EJS partials. Let's reuse that skill.

In `views/partials/navbar.ejs`:

```html
<nav>
  <a href="/">Home</a>
  <a href="/about">Contact Us</a>
</nav>
```

In `views/contact.ejs`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact</title>
</head>
<body>
  <%- include('partials/navbar.ejs') %>
  <h1>Contact Form</h1>
</body>
</html>
```

🎓 **You Do:** Set up `home.ejs` with HTML boilerplate, the same navbar partial and a Home heading.

## Test the application

```bash
node server.js
```

Visit [http://localhost:3000](http://localhost:3000). Check that both navbar links work.

> 💡 When you change `server.js`, stop the server with `Ctrl+C` and run `node server.js` again. Changes to EJS or CSS usually only need a browser refresh. Add all new routes above `app.listen()`.
