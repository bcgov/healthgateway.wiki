## Class Component

```typescript
import { Watch } from "vue-property-decorator";
```
```typescript
    @Watch("ticketIsProcessed")
    private onTicketIsProcessedChanged(value: boolean): void {
        if (value) {
            this.redirect();
        }
    }
```

## Composition API

```typescript
import { watch } from "vue";
```
```typescript
watch(ticketIsProcessed, (value: boolean) => {
    if (value) {
        redirect();
    }
});
```
When watching complex objects, and the trigger should only be attached to changes of a particular property, such as `route.value.query` when using `useRoute()`. You can use a resolver function to target the property you're interested in watching.
```typescript
watch(
  () => route.value.query,
  (value) => {
    if (value.registration === "success") {
            router.replace({ query: {} });
            appTourComponent.value?.showModal();
        }
});
```

## Documentation

- [watch()](https://vuejs.org/api/reactivity-core.html#watch)
- [Watchers](https://vuejs.org/guide/essentials/watchers.html)
- [Watcher Debugging](https://vuejs.org/guide/extras/reactivity-in-depth.html#watcher-debugging)
