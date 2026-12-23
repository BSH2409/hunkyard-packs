---
surface: architecture
tier: edit
languages: kotlin
---

- [replace-non-null-assertions] Use a safe call, an elvis fallback, or `requireNotNull` with a message instead of `!!` in the code you write.
  prefer: val user = requireNotNull(cache[id]) { "user $id is not cached" }
  avoid: val user = cache[id]!!
- [expose-read-only-collections] Expose read-only `List`, `Map`, and `Set` types from public APIs and keep mutable collections private.
  prefer: val items: List<Item> get() = _items
  avoid: val items: MutableList<Item>
- [update-state-with-copy] Update data class state with `copy` instead of mutable properties.
  prefer: state = state.copy(isLoading = false)
  avoid: state.isLoading = false
- [model-states-with-sealed-types] Model mutually exclusive states as a sealed interface whose variants carry their own data.
  prefer: sealed interface UiState { data object Loading : UiState; data class Loaded(val items: List<Item>) : UiState }
  avoid: data class UiState(val isLoading: Boolean, val items: List<Item>?, val error: String?)
- [scope-extensions-narrowly] Define extension functions on the specific receiver type they serve instead of `Any` or broad generic types.
- [name-interfaces-by-behavior] Name interfaces for their behavior without an `I` prefix.
  prefer: interface Clickable
  avoid: interface IClickable
