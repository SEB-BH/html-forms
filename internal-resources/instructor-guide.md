<h1>
  <span class="headline">HTML Forms</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Delivery plan

- Guided code-along: about 48 minutes (including short You Dos).
- Independent practice: about 40 minutes. Allow extra time if students need it; avoid using the practice time to teach more concepts.
- Level ups are optional and outside the time estimate.

Use the same contact form throughout the code-along. Before showing a fix, let students predict and observe an unmatched route, an unparsed request body and a missing field name. Ask students to use the terminal, browser URL and Network tab as debugging tools.

The navbar partial is review, not new instruction. Keep validation simple: demonstrate `required`, bypass it in the browser, and reject an empty value on the server. Use fake data only. Do not introduce database storage, checkbox-to-Boolean conversion, numeric conversion, method-override, regex, or advanced middleware in this lesson. These can be taught when needed. Redirects are optional level-up content (Fruits teaches them again).

## Practice checkpoints

- Appointment: GET route renders a page, POST route receives three named fields, missing name is rejected.
- Support ticket: students choose their own paths; verify POST, appropriate controls, required name and description in both environments, checkbox observations without conversion.
- Product search: GET results route reads `req.query`; copied URLs reproduce the query, and values are not read from `req.body`.

If students get stuck, ask which request the browser sent, which route matches it, and which property on `req` should contain the data. Avoid writing the solution for them.

## Diagrams

All four diagrams in the revised lesson were AI-generated using programmatic drawing. The images are included locally and labeled in the student-facing content.
