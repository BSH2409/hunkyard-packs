---
surface: rails
tier: edit
languages: ruby
paths: app/controllers/*.rb, app/controllers/**/*.rb, config/routes.rb
---

- [route-resource-lifecycle] Route an action such as cancel or publish as its own resource with the matching CRUD action.
  prefer: resources(:orders) { resource :cancellation, only: :create }
  avoid: resources(:orders) { post :cancel, on: :member }
- [filter-params-with-expect] Use `params.expect` with the permitted fields when a Rails 8 or later action requires a parameter object for mass assignment.
  prefer: params.expect(order: [:reference])
  avoid: params.require(:order).permit(:reference)
- [filter-params-with-permit] Call `permit` on the required parameter object before mass assignment in Rails versions without `params.expect`.
  prefer: params.require(:order).permit(:reference)
  avoid: params.require(:order)
- [delegate-controller-transitions] Call a model or service method for a domain state change instead of writing it in the controller action.
- [limit-generated-routes] List a controller's implemented REST actions with `only:` in the route declaration when it exposes only part of a resource's lifecycle.
  prefer: resources :orders, only: [:index, :show]
  avoid: resources :orders
- [render-turbo-validation-status] Return HTTP 422 with the form response when re-rendering a Turbo form after validation fails.
  prefer: render :new, status: 422
  avoid: render :new
