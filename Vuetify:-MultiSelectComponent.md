## General

- Swap `<MultiSelectComponent` for `<v-select>`.
- Swap `:values` and `@update:values` props for `v-model`.
- Swap `:options` prop for `:items`.
- Swap `placeholder` prop for `hint`.
  - Optionally, apply the `persistent-hint` prop.
- Populate `label` prop to identify the field.
- Apply the `multiple`, `chips`, `closable-chips`, and `hide-selected` props to imitate `<MultiSelectComponent>` behaviour.
- Apply the `eager` prop to improve performance with a large number of items.

## Example Code

```
<v-select
    v-model="selectedMedicationOptions"
    :items="medicationOptions"
    label="Medications"
    hint="Choose medications"
    persistent-hint
    multiple
    chips
    closable-chips
    hide-selected
    eager
/>
```

## Example Output

![image](https://github.com/bcgov/healthgateway/assets/16570293/0dc38059-c1d0-4586-91db-94732ff6d300)
