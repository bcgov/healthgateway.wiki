## Class Component

```typescript
    focusOnDate(date: DateWrapper): void {
        const dateEpoch = date.fromEpoch();
        const container = this.$refs[dateEpoch] as HTMLElement[];
        container[0].querySelector("button")?.focus();
    }
```
```html
    <div
        v-for="dateGroup in dateGroups"
        :key="dateGroup.key"
        :ref="dateGroup.key"
    >
    </div>
```

## Composition API

```typescript
import { ref } from "vue";
```
```typescript
const dateRefs = ref(new Map<string, HTMLElement>());
```
```typescript
function focusOnDate(date: DateWrapper): void {
    const dateEpoch = date.fromEpoch();
    const container = dateRefs.get(dateEpoch);
    container?.querySelector("button")?.focus();
}
```
```html
    <div
        v-for="dateGroup in dateGroups"
        :key="dateGroup.key"
        :ref="(el) => dateRefs.set(dateGroup.key, el)"
    >
    </div>
```

## Notes

- This is a complicated example where we are storing a collection of references that we want to index by a key. A Map wouldn't be needed in other instances.

## Documentation

- [Template Refs](https://vuejs.org/guide/essentials/template-refs.html)
  - [Function Refs](https://vuejs.org/guide/essentials/template-refs.html#function-refs)
