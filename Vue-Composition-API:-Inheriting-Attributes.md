## Class Component

```typescript
// eslint-disable-next-line @typescript-eslint/no-explicit-any
const options: any = {
    inheritAttrs: false,
};

@Component(options)
```

## Composition API

```typescript
<script lang="ts">
export default {
    inheritAttrs: false
}
</script>
<script setup lang="ts">
    // ...setup logic
</script>
```

## Notes

- By default, unknown attributes will be passed along to the root element of the template. To pass them to a different element, use `v-bind="$attrs"` on that element and set `inheritAttrs` to `false` in a normal `<script>` block (not the `<script setup>` block).

## Documentation

- [Fallthrough Attributes](https://vuejs.org/guide/components/attrs.html)
  - [Disabling Attribute Inheritance](https://vuejs.org/guide/components/attrs.html#disabling-attribute-inheritance)
