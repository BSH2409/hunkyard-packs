# Architecture

- [one-owner] Give each piece of data and each business rule exactly one owning module; other modules ask the owner instead of reaching into its storage.
- [depend-inward] Point dependencies from delivery and infrastructure code toward domain code, never the reverse.
- [boundary-by-change] Draw module boundaries around things that change together, not around technical layers alone.
- [explicit-contracts] Make every boundary between modules or services an explicit contract with defined inputs, outputs and errors.
- [no-cycles] Do not create dependency cycles between modules; extract the shared part or invert one dependency.
- [state-machine] Model a lifecycle as named states with explicit allowed transitions, and reject every other transition.
- [persist-progress] Persist the state of a multi-step workflow after each step so it can resume after a crash.
- [side-effects-at-edges] Keep decision logic free of I/O and perform side effects at the edge of the operation.
- [config-over-fork] Express environment differences as configuration, not as branches on the environment name.
- [reversible-first] Prefer the design that is cheapest to undo, and record the reason when choosing an irreversible one.
