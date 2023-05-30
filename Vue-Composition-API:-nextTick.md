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
To attach to the created lifecycle hook (Vue 2.7, doesn't accept async in `<script setup>`) place the call directly within the `<script>` tag
```typescript
nextTick(() => {
  // ... perform aditional actions in callback
});
```
## Documentation

- [nextTick()](https://vuejs.org/api/general.html#nexttick)
