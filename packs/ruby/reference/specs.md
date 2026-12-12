---
surface: testing
tier: edit
languages: ruby
paths: spec/*_spec.rb, spec/**/*_spec.rb, spec/factories/*.rb, spec/factories/**/*.rb
---

- [stub-specific-receiver] In RSpec, stub the collaborator instance supplied to the subject instead of using `allow_any_instance_of`.
  prefer: allow(client).to receive(:status).and_return(:ready)
  avoid: allow_any_instance_of(Client).to receive(:status).and_return(:ready)
- [build-unpersisted-factories] In FactoryBot specs that exercise neither persistence nor persistence callbacks, use `build` instead of `create`.
  prefer: order = build(:order)
  avoid: order = create(:order)
- [evaluate-factory-time-per-instance] When a FactoryBot attribute depends on the current time, declare it in a block so each instance evaluates it.
  prefer: received_at { Time.current }
  avoid: received_at { FACTORY_LOAD_TIME }
- [match-area-test-framework] When adding tests to an area, use the test framework already used there instead of mixing Minitest and RSpec.
