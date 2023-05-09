## Class Component

```typescript
    async mounted(): Promise<void> {
        await this.$nextTick();
        
        //...perform additional actions
    }
```

## Composition API

```typescript
import { nextTick, onMounted } from "vue";
```
```typescript
onMounted(async () => {
    await nextTick();
    
    //...perform additional actions
});
```

## Documentation

- [nextTick()](https://vuejs.org/api/general.html#nexttick)
