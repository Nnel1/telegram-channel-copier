# SDK feasibility notes

## Confirmed from the public exteraGram SDK documentation

- Plugins are Python files with top-level metadata and a class derived from BasePlugin.
- Lifecycle hooks include on_plugin_load and on_plugin_unload.
- The SDK exposes update hooks such as on_update_hook and on_updates_hook.
- The SDK exposes Telegram request helpers and send helpers for text and media paths.
- The repository catalog requires an extera-plugins.json index with exact file path, byte size, and SHA-256.

## Not yet verified on exteraGram 13.1.1 (72379)

- Exact update object shape for channel posts on this build.
- Supported method to fetch all channel history pages.
- A supported way to download/reuse existing Telegram media without violating protected-content restrictions.
- Correct media-group/album reconstruction.
- Persistent plugin storage API and behavior across process death.

## Release gate

Do not publish an installable catalog entry until the above behavior is implemented and tested. Never treat access to a private channel as permission to circumvent its protected-content flag.
