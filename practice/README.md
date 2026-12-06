<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Practice</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to build and test several forms without following a step-by-step solution.

## Before you start

Keep using the application we built today. Each exercise adds a new EJS page, a link in the shared navbar and one or more routes to `server.js`. Reuse the existing middleware and stylesheet.

For each exercise, decide which route **displays** the form and which route **handles** the submission. Test the form in the browser, inspect the Network tab and check the submitted data in the terminal.

> 💡 You already have a working contact form. Use it as a reference, but try writing the new code yourself first. We are not using a database yet.

## 🎓 You Do 1: Appointment request (10 min)

A clinic in Manama wants a page where visitors can request an appointment. Use made-up information for testing.

- Display the form at `GET /appointments/new`.
- Submit it to `POST /appointments`.
- Collect the visitor's name, preferred date and department (Dental, General Practice or Eye Care).
- Make the name and date required in the browser. Reject a missing name on the server.
- Log the submitted object and send it back to the browser.
- Add the appointment page to the navbar.

Try two different departments and confirm that the data changes. Test what happens if you temporarily remove the name field's `name` attribute, then restore it.

Example submission (your keys and option values may differ):

```javascript
{ name: 'Sara', date: '2027-01-10', department: 'dental' }
```

## 🎓 You Do 2: IT support ticket (15 min)

Employees at a company need to report technical problems.

Create a new page that lets an employee enter their name and a description of the problem, select a department, choose a priority (low, medium or high) and indicate whether they need a phone call.

Requirements:

- Add the page to the navbar.
- Choose appropriate form controls and meaningful property names.
- Decide the URL and HTTP method for displaying and submitting the form. Use POST to submit.
- Require a name and description in the browser and on the server.
- Log and return the submitted data.
- Test the phone-call option both selected and not selected. You do not need to convert the value to a Boolean.
- Try bypassing the browser validation. The server should reject an empty required value.

**Think:** If you accidentally give your description field an `id` but no `name`, how would you debug the problem?

## 🎓 You Do 3: Product search (10 min)

An online shop wants a page where customers can search its catalogue.

- Build a form with a search term, a category and an optional maximum price.
- Use a GET request to submit it to a results route.
- Show the submitted search criteria in the browser by sending the received object. You do not need to filter any actual products.
- Add the search page to the navbar.

Decide your own URLs, field names and category options. Try different combinations and check the URL. Copy a results URL into a new browser tab. Do you get the same result? Why?

**Think:** Why is GET a better choice for this form than POST?

## Review (5 min)

Compare your three forms. Can you explain:

- How Express knows which route to run?
- How a field becomes a property on `req.body` or `req.query`?
- Why the GET form puts values in the URL but the POST forms do not?
- How to tell whether validation occurred in the browser or on the server?

## Level Up: Search Google

Create a form that submits a GET request to `https://www.google.com/search`. Google expects a query parameter named `q`. Can you build your own search box without writing any JavaScript? Try changing the field name and observe the result.

## Level Up: Redirect after submission

When your support ticket is submitted successfully, send the user to a confirmation page instead of returning the object.

Create a GET route for your confirmation page and use `res.redirect('/your-confirmation-url')` in the successful POST handler (replace the path with your chosen URL). Inspect the Network tab and find the POST and the following GET request.

No data needs to be saved yet. We will learn how to save form submissions and convert checkbox values in our Fruits application.
