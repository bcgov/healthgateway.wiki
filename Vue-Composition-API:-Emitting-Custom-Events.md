## Class Component

```typescript
import { Emit } from "vue-property-decorator";
```
```typescript
    @Emit("decremented")
    decrement(): number {
        this.count--;
        return this.count;
    }

    @Emit()
    private onClose(): void {
        return;
    }
```

## Composition API

```typescript
const emit = defineEmits<{
    (e: "decremented", newValue: number): void;
    (e: "on-close"): void;
}>();
```
```typescript
function decrement(): void {
    count.value--;
    emit("decremented", count.value);
}

function onClose(): void {
    emit("on-close");
}
```

## Documentation

- [\<script setup\>](https://vuejs.org/api/sfc-script-setup.html)
  - [defineProps() & defineEmits()](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
  - [TypeScript-only Features](https://vuejs.org/api/sfc-script-setup.html#typescript-only-features)
