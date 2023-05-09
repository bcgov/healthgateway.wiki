## Class Component

```typescript
    created(): void {
        // perform actions after component is created
    }
    
    mounted(): void {
        // perform actions after component is mounted
    }
```

## Composition API

```typescript
import { onCreated, onMounted } from "vue";
```
```typescript
onCreated(() => {
    // perform actions after component is created
});
onMounted(() => {
    // perform actions after component is mounted
});
```

## Notes

- The `beforeDestroy` event has been renamed to `beforeUnmount`.
- The `destroyed` event has been renamed to `unmounted`.

## Documentation

- [Lifecycle Hooks](https://vuejs.org/guide/essentials/lifecycle.html)
- [Composition API: Lifecycle Hooks](https://vuejs.org/api/composition-api-lifecycle.html)
