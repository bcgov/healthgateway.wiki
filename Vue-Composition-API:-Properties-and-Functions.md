## Class Component

```typescript
    count = 0;
```
```typescript
    increment(): void {
        this.count++;
    }
```

## Composition API

```typescript
import { ref } from "vue";
```
```typescript
const count = ref(0);
```
```typescript
function increment(): void {
    count.value++;
}
```

## Notes

- Since properties and functions are no longer accessed with the `this.` prefix, be sure to verify that no function parameters share the same names, as a conflict can lead to cryptic bugs.
- `ref()` returns an object that wraps the desired type, allowing access through the `value` property.
- The parameter passed to `ref()` is the initial value and is how the type is inferred.
- Complex types can be specified via a generic argument.

  ```typescript
  const count = ref<number | undefined>(undefined);
  ```
    
  If you supply a generic argument but omit the initial value, it infers the type as a union that includes `undefined`.
  
  ```typescript
  const count = ref<number>();
  ```
  
  (This is equivalent to the previous example.)

## Documentation

- [ref()](https://vuejs.org/api/reactivity-core.html#ref)
- [Reactive Variables with ref()](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive-variables-with-ref)
- [Typing ref()](https://vuejs.org/guide/typescript/composition-api.html#typing-ref)
