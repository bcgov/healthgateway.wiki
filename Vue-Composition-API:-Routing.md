## Class Component

```typescript
    redirect(): void {
        const path = this.$route.query.redirect
            ? this.$route.query.redirect.toString()
            : "/";
        this.$router.push({ path });
    }
```

## Composition API

```typescript
import { useRoute, useRouter } from "vue-router";
```
```typescript
const route = useRoute();
const router = useRouter();
```
```typescript
function redirect(): void {
    const path = route.query.redirect
        ? route.query.redirect.toString()
        : "/";
    router.push({ path });
}
```

## Documentation

- [Vue Router and the Composition API](https://router.vuejs.org/guide/advanced/composition-api.html)
