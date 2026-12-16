---
surface: rails
tier: edit
languages: ruby
paths: app/views/**/*.erb, app/helpers/*.rb, app/helpers/**/*.rb
---

- [pass-partial-locals] Read the data a reusable partial needs from render locals supplied by its caller.
  prefer: <%= order.reference %>
  avoid: <%= @order.reference %>
- [provide-view-records] Pass the records from the action or presenter instead of querying Active Record in the template when a view needs database records.
- [mark-only-trusted-html-safe] Call `html_safe` or `raw` only on markup built from escaped values or trusted literals.
  prefer: safe_join([tag.strong(user.name), note])
  avoid: "<strong>#{user.name}</strong>".html_safe
