---
surface: rails
tier: edit
languages: ruby
paths: app/views/**/*.erb, app/helpers/*.rb, app/helpers/**/*.rb
---

- [pass-partial-locals] When a reusable partial needs data supplied by its caller, read that data from render locals.
  prefer: <%= order.reference %>
  avoid: <%= @order.reference %>
- [provide-view-records] When a view needs database records, pass the records from the action or presenter instead of querying Active Record in the template.
