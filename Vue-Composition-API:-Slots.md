## Class Component

```typescript
    get hasSlot(): boolean {
        return this.$slots.default !== undefined;
    }
```

## Composition API

```typescript
import { computed, useSlots } from "vue";
```
```typescript
const slots = useSlots();
```
```typescript
const hasSlot = computed(() => slots.default !== undefined);
```

## Documentation

- [\<script setup\>](https://vuejs.org/api/sfc-script-setup.html)
  - [useSlots() & useAttrs()](https://vuejs.org/api/sfc-script-setup.html#useslots-useattrs)
