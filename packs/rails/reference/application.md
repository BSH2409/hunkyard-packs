---
surface: rails
tier: edit
languages: ruby
paths: app/controllers/*.rb, app/controllers/**/*.rb, config/routes.rb
---

- [filter-params-with-expect] When a Rails 8 or later action requires a parameter object for mass assignment, use `params.expect` with its permitted fields.
  prefer: params.expect(order: [:reference])
  avoid: params.require(:order)
- [filter-params-with-permit] In Rails versions without `params.expect`, call `permit` on the required parameter object before mass assignment.
  prefer: params.require(:order).permit(:reference)
  avoid: params.require(:order)
- [delegate-controller-transitions] When a controller action implements a domain state transition, delegate the transition to a model or service method.
- [route-resource-lifecycle] When an action creates or removes a distinct resource, route it through `resource` or `resources` with the matching CRUD action.
- [limit-generated-routes] When a controller exposes only part of a resource's lifecycle, list its implemented REST actions with `only:` in the route declaration.
  prefer: resources :orders, only: [:index, :show]
  avoid: resources :orders
- [render-turbo-validation-status] When re-rendering a Turbo form after validation fails, return HTTP 422 with the form response.
  prefer: render :new, status: 422
  avoid: render :new
