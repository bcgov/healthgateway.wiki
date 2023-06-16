## General

- icon variants:
  - Swap `<hg-button>` for `<HgIconButtonComponent>`.
- icon-input variant:
  - Swap `<hg-button>` for `<HgIconButtonComponent>` inside an [icon slot](https://vuetifyjs.com/en/components/text-fields/#icon-slots) on `<v-text-field>`.
- primary, secondary, danger, success, and link variants:
  - Swap `<hg-button>` for `<HgButtonComponent>`. See [Vuetify: hg-button (HgButtonComponent)](https://github.com/bcgov/healthgateway/wiki/Vuetify:-hg‐button-(HgButtonComponent)).
- carousel and nav variants:
  - Stop using `<hg-button>`.

## Variant

### icon

```
<HgIconButtonComponent icon="fa-bars" />
```

### icon-light

```
<HgIconButtonComponent icon="fa-bars" />
```

By default, the icon is white on dark backgrounds and black on light backgrounds.