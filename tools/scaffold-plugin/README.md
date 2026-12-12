# scaffold-plugin

Automates the process of scaffolding a new plugin. It takes a plugin-name as an argument and generates the corresponding folder structure and files in the appropriate location.

## How it works

The script copies templates from `tools/scaffold-plugin/templates` into `app/_kong_plugins/plugin-name` and preserves existing files.

## How to run it

Running the script with the plugin name `my-plugin`:

```bash
node tools/scaffold-plugin/index.js my-plugin
```

will generate the folder `app/_kong_plugins/my-plugin`, with all the necessary files copied from `tools/scaffold-plugin/templates`.
