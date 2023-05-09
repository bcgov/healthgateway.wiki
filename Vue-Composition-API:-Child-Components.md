## Class Component

```typescript
import Vue from "vue";
import { Component } from "vue-property-decorator";

import OtherComponent from "@/components/OtherComponent.vue";

// eslint-disable-next-line @typescript-eslint/no-explicit-any
const options: any = {
    components: {
        OtherComponent,
    },
};

@Component(options)
export default class LandingView extends Vue {
}
```

## Composition API

```typescript
import OtherComponent from "@/components/OtherComponent.vue";
```

## Documentation

- [\<script setup\>](https://vuejs.org/api/sfc-script-setup.html)
  - [Using Components](https://vuejs.org/api/sfc-script-setup.html#using-components)
