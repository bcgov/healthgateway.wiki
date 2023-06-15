## General

- Swap `<hg-button>` for `<HgButtonComponent>` (primary, secondary, danger, success, link variants).
  - Using full names makes it easier to track down references.
- Swap `<hg-button>` for `<HgIconButtonComponent>` (icon variants).
- Stop using `<hg-button>` (carousel, nav variants).
- Because it's easier to use imported components in Vue 3 with Composition API single-file components, instead of registering the component globally, import it in each file it is used.

## Variants

### primary

```
<HgButtonComponent>
```

### secondary

```
<HgButtonComponent variant="secondary">
```

### danger

```
<HgButtonComponent color="error">
```

### success

```
<HgButtonComponent color="success">
```

### link

```
<HgButtonComponent variant="link">
```

### link-danger

```
<HgButtonComponent variant="link" color="error">
```