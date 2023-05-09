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

## Documentation

- [watch()](https://vuejs.org/api/reactivity-core.html#watch)
- [Watchers](https://vuejs.org/guide/essentials/watchers.html)
- [Watcher Debugging](https://vuejs.org/guide/extras/reactivity-in-depth.html#watcher-debugging)
