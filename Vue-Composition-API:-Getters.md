## Class Component

```typescript
    slideIndex = 0;
```
```typescript
    get isFirstSlide(): boolean {
        return this.slideIndex === 0;
    }
```

## Composition API

```typescript
import { computed, ref } from "vue";
```
```typescript
const slideIndex = ref(0);
```
```typescript
const isFirstSlide = computed(() => slideIndex.value === 0);
```

## Notes

- When converting getters, beware of naming conflicts with function parameters that may appear now that getters are no longer accessed with the `this.` prefix.

## Documentation

- [computed()](https://vuejs.org/api/reactivity-core.html#computed)
- [Computed Properties](https://vuejs.org/guide/essentials/computed.html)
- [Computed Debugging](https://vuejs.org/guide/extras/reactivity-in-depth.html#computed-debugging)
- [Typing computed()](https://vuejs.org/guide/typescript/composition-api.html#typing-computed)
