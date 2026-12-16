---
surface: testing
tier: edit
languages: ruby
paths: spec/*_spec.rb, spec/**/*_spec.rb, spec/factories/*.rb, spec/factories/**/*.rb
---

- [stub-specific-receiver] Stub the collaborator instance supplied to the subject instead of using `allow_any_instance_of` in RSpec.
  prefer: allow(client).to receive(:status).and_return(:ready)
  avoid: allow_any_instance_of(Client).to receive(:status).and_return(:ready)
- [build-unpersisted-factories] Use `build` instead of `create` in FactoryBot specs that exercise neither persistence nor persistence callbacks.
  prefer: order = build(:order)
  avoid: order = create(:order)
- [evaluate-factory-time-per-instance] Declare a FactoryBot attribute that depends on the current time in a block, so each instance evaluates it.
  prefer: received_at { Time.current }
  avoid: received_at { FACTORY_LOAD_TIME }
- [match-area-test-framework] Use the test framework already used there instead of mixing Minitest and RSpec when adding tests to an area.
