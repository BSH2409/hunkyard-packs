---
surface: frontend
tier: edit
languages: all
paths: *.vue, **/*.vue
---

- [use-script-setup] Write new single-file components with `<script setup lang="ts">` and the Composition API, unless the project uses another style.
- [preserve-reactivity-on-destructure] Destructure reactive objects with `toRefs` and a Pinia store's state with `storeToRefs`, taking actions directly from the store.
  prefer: const { total } = storeToRefs(cart)
  avoid: const { total } = cart
- [watch-property-getters] Watch a reactive property through a getter instead of passing the whole reactive object.
  prefer: watch(() => route.params.id, loadAuction)
  avoid: watch(route, loadAuction)
- [key-v-for-by-identity] Give each `v-for` item a stable unique primitive key instead of its index or an object.
  prefer: :key="auction.id"
  avoid: :key="index"
- [separate-v-if-from-v-for] Put `v-if` and `v-for` on different elements, or iterate over a filtered computed list.
  prefer: v-for="auction in openAuctions"
  avoid: v-for="auction in auctions" v-if="auction.isOpen"
- [type-props-and-emits] Declare props and emits in TypeScript components with `defineProps<Props>()` and `defineEmits<Events>()`.
- [clean-up-on-unmount] Use `onUnmounted` to remove the timers, listeners and subscriptions a component creates.
- [read-dom-after-next-tick] Await `nextTick()` before reading or measuring the DOM after changing state.
- [keep-computed-pure] Keep computed getters free of side effects, async work, and DOM access.
