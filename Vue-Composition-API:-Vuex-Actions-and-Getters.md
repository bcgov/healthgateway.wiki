## Class Component

```typescript
import { Action, Getter } from "vuex-class";
```
```typescript
    @Action("setTooManyRequestsWarning", { namespace: "errorBanner" })
    setTooManyRequestsWarning!: (params: { key: string }) => void;
    
    @Getter("isValidIdentityProvider", { namespace: "user" })
    isValidIdentityProvider!: boolean;
```

## Composition API

```typescript
import { computed } from "vue";

import container from "@/plugins/container";
import { STORE_IDENTIFIER } from "@/plugins/inversify";
import { IStoreProvider } from "@/services/interfaces";
```
```typescript
const storeProvider = container.get<IStoreProvider>(STORE_IDENTIFIER.StoreProvider);
const store = storeProvider.getStore();
```
```typescript
const isValidIdentityProvider = computed<boolean>(() => store.getters["user/isValidIdentityProvider"]);

function setTooManyRequestsWarning(params: { key: string }): void {
    store.dispatch("errorBanner/setTooManyRequestsWarning", params);
}
```

## Notes

- The signatures for the action functions can be simplified, though this will require updating the callers to match.

  ```typescript
  function setTooManyRequestsWarning(key: string): void {
      store.dispatch("errorBanner/setTooManyRequestsWarning", { key });
  }
  ```

- If an action is only called once, the action function can be refactored away and `store.dispatch` can be called directly.

- After migrating to Vue 3 and Vuex 4, `useStore()` will be available to simplify retrieval of the store.

  ```typescript
  import { computed } from "vue";
  import { useStore } from "vuex";
   ```
   ```typescript
  const store = useStore();
   ```

- After the migration, it will also be possible to supply correct typings for the store.

## Documentation

- [Vuex 4 Composition API](https://vuex.vuejs.org/guide/composition-api.html)
- [Vuex 4 TypeScript Support](https://vuex.vuejs.org/guide/typescript-support.html)
