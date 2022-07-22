# JetBrains Rider Configuration

## Code Formatting in JetBrains Rider

If using JetBrains Rider, you can use a code cleanup action to format C# and Razor files according to the project's code style. You can have Rider automatically perform this action whenever the file is manually saved.

You can also configure Rider to automatically format Vue and TypeScript files when they are saved, using eslint --fix, similar to how the Prettier extension works in VS Code.

Open the Rider settings (CTRL+ALT+S on Windows) and navigate to "Actions on Save" under "Tools". There, you can find the "Reformat and Cleanup Code" action and the "Run eslint --fix" action.

![actions-on-save-initial](https://user-images.githubusercontent.com/16570293/179638876-702a7360-059d-4c40-8234-7773500a432a.png)

For the code cleanup, you'll want to select our customized profile labelled "HG Full Cleanup". It's configured to only apply changes to C# and Razor files.

To perform the eslint --fix action, you'll need to enable ESLint integration in Rider. There should be an "Enable ESLint..." link that takes you directly to these settings. Adjust them to enable automatic ESLint configuration for files with a "ts" or "vue" extension and to run eslint --fix on save.

![eslint-configuration](https://user-images.githubusercontent.com/16570293/179639044-d6fbf6e7-c40a-4bdd-b01f-69dc9e410736.png)

If you click the "All actions on save..." link, you'll be returned to the settings page and you should now see both actions enabled.

![actions-on-save-complete](https://user-images.githubusercontent.com/16570293/179639092-068afdbe-e1fc-4a96-9118-626fe17c8ac1.png)