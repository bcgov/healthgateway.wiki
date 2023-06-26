## General

- Replace `<hg-dropdown>` with `<v-menu>` using `<HgButtonComponent>`. See example below.

## Example Code

```
<HgButtonComponent append-icon="fas fa-caret-down">
    <span>Save as</span>
    <v-menu activator="parent">
        <v-list>
            <v-list-item
                title="Image (BC proof)"
                @click="showDownloadImageModal()"
            />
            <v-list-item
                title="PDF (Federal proof)"
                @click="showDownloadPdfModal()"
            />
        </v-list>
    </v-menu>
</HgButtonComponent>
```

## Example Output

![image](https://github.com/bcgov/healthgateway/assets/16570293/206632e5-1af4-4130-a676-aa7e6372c72c)