---
surface: frontend
tier: edit
languages: typescript, javascript
paths: *.vue, **/*.vue
---

- [use-script-setup] Write new single-file components with script setup in TypeScript and the Composition API.
- [preserve-reactivity-on-destructure] Destructure reactive objects with `toRefs` and Pinia stores with `storeToRefs`.
  prefer: const { total } = storeToRefs(cart)
  avoid: const { total } = cart
- [keep-computed-pure] Keep computed getters free of side effects, async work, and DOM access.
- [watch-property-getters] Watch a reactive property through a getter instead of passing the whole reactive object.
  prefer: watch(() => route.params.id, loadAuction)
  avoid: watch(route, loadAuction)
- [key-v-for-by-identity] Give each `v-for` item a stable unique primitive key instead of its index or an object.
  prefer: :key="auction.id"
  avoid: :key="index"
- [separate-v-if-from-v-for] Put `v-if` and `v-for` on different elements, or iterate over a filtered computed list.
  prefer: v-for="auction in openAuctions"
  avoid: v-for="auction in auctions" v-if="auction.isOpen"
- [type-props-and-emits] Declare props and emits with type-based `defineProps<Props>()` and `defineEmits<Events>()`.
- [clean-up-on-unmount] Remove the timers, listeners, and subscriptions a component creates in `onUnmounted`.
- [read-dom-after-next-tick] After changing state, await `nextTick()` before reading or measuring the DOM.
