---
surface: testing
tier: edit
languages: typescript, javascript
paths: *.test.tsx, **/*.test.tsx, *.test.jsx, **/*.test.jsx, *.spec.tsx, **/*.spec.tsx, *.spec.jsx, **/*.spec.jsx
---

- [query-by-role] Find elements by accessible role, label, or text before falling back to test ids in component tests.
  prefer: screen.getByRole("button", { name: "Save" })
  avoid: screen.getByTestId("save-button")
- [await-user-events] Create a user with `userEvent.setup()` at the start of each test and await each interaction.
  prefer: await user.click(saveButton)
  avoid: user.click(saveButton)
- [find-async-elements] Wait for asynchronously rendered elements with `findBy` queries or `waitFor` instead of timers.
- [render-real-children] Render child components instead of mocking them in component tests, unless a child reaches an external service or needs an API the test environment lacks.
- [assert-rendered-output] Assert on rendered text, roles, and states instead of snapshotting a component's markup.
