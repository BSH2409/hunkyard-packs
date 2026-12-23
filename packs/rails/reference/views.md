---
surface: rails
tier: edit
languages: ruby
paths: app/views/**/*.erb, app/helpers/*.rb, app/helpers/**/*.rb
---

- [pass-partial-locals] Read the data a reusable partial needs from render locals supplied by its caller.
  prefer: <%= order.reference %>
  avoid: <%= @order.reference %>
- [provide-view-records] Pass a view its records from the action or presenter instead of querying Active Record in the template.
- [mark-only-trusted-html-safe] Call `html_safe` or `raw` only on markup built from escaped values or trusted literals.
  prefer: tag.strong(user.name)
  avoid: "<strong>#{user.name}</strong>".html_safe
