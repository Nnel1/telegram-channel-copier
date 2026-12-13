# Telegram Channel Copier for exteraGram

**Status: research/prototype — not installable yet.**

This repository is intended for an exteraGram Android plugin that copies messages from a source channel to a destination channel as new posts (not Telegram forwards), and optionally mirrors new posts.

## Safety and scope

- The plugin must never bypass Telegram's protected-content / no-forwards restrictions.
- It must only operate on chats the signed-in account can access and on destination channels where the account can post.
- It must not request or store Telegram login codes, passwords, API hashes, or session files.
- A full-history copy, media copying, album preservation, edit/delete synchronization, and reliable background operation are **not implemented or claimed** until tested on the target app build.

## Target

- exteraGram Android 13.1.1 (72379), subject to SDK compatibility testing.
- Python plugin SDK documented at https://plugins.exteragram.app/docs

## Planned milestones

1. Confirm plugin metadata/index format and install a harmless diagnostic plugin.
2. Verify update hooks and identify new channel messages without interfering with normal Telegram behavior.
3. Add explicit source/destination selection and a dry-run mode.
4. Implement text-only live copying, with duplicate protection and protected-content checks.
5. Test media and album handling using a channel whose owner has authorized copying.
6. Implement bounded history migration, resume state, rate limiting, and error reporting.
7. Publish a catalog index only when the downloadable plugin is tested and its SHA-256/size metadata are generated.

## Why this is not yet listed in the in-app catalog

The exteraGram catalog verifies every plugin's exact file size and SHA-256 from extera-plugins.json. Publishing an empty or nonfunctional plugin entry would be misleading. The index will be added with the first tested release.

## Development references

- SDK: https://plugins.exteragram.app/docs
- Plugin class and update hooks: https://plugins.exteragram.app/docs/plugin-class
- Client utilities: https://plugins.exteragram.app/docs/client-utils
- Plugin repositories: https://plugins.exteragram.app/docs/plugin-repositories
