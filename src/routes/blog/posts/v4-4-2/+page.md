---
title: "Files v4.4.2: Large archives open up to 100x faster"
description: Archives with thousands of files now open up to 100 times faster, the selection rectangle scrolls with your mouse wheel, and Files tells you exactly what's wrong when your settings file has a mistake.
thumbnail: /blog-resources/v4-4-2/Hero.webp
date: 12/21/2026
author: files-community
---

Today we are releasing **Files Preview v4.4.2** for users of the preview version.

An update icon should be displayed in the top right corner of the app for existing users, while new users can get started from our [download](/download/) page. Additionally, you can help support the project by purchasing Files on the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) or by sponsoring us on [GitHub](/sponsor). Your support is greatly appreciated but entirely optional.

## Contents

- [What's new in Files v4.4.2](#whats-new-in-files-v442)
  - [Faster archives](#faster-archives)
  - [Scrolling while selecting](#scrolling-while-selecting)
  - [Clearer settings errors](#clearer-settings-errors)
  - [Faster folders and tags](#faster-folders-and-tags)
- [Fixes](#fixes)

## What's new in Files v4.4.2

### Faster archives

Large archives now open up to 100 times faster. Files shows items as it reads them, so even a zip with 30,000 files starts showing its contents in under a second. (Thanks @yair100!)

### Scrolling while selecting

You can now scroll with the mouse wheel while dragging a selection rectangle, which makes it easy to select more items than fit on the screen. (Thanks @shrimqy!)

### Clearer settings errors

If your settings or tags file has a value Files can't read, Files now tells you which setting it is and on which line. You can open the file to fix it or reset your settings, and Files uses the default value in the meantime. (Thanks @yair100!)

### Faster folders and tags

Large folders open faster, especially in the Details layout, and tags with thousands of items load several times faster. Scrolling, switching layouts and copying many small files are quicker too. (Thanks @yair100!)

## Fixes

- Fixed an issue where copying from a password-protected archive asked for the password for every file.
- Fixed an issue where path suggestions didn't work in archives for folder names with brackets or a plus sign.
- Fixed an issue where **Run with PowerShell** didn't work for scripts inside archives.
- Fixed an issue where some items were missing from a folder after many changes at once.
- Fixed an issue where the file list could stop updating when items changed quickly.
- Fixed an issue where the whole file list reloaded when only a few items were added or removed.
- Fixed an issue where files cut in File Explorer were deleted when pasting them in Files was cancelled or skipped.
- Fixed an issue where creating a shortcut replaced an existing shortcut with the same name.
- Fixed an issue where renaming a shortcut to an empty name left a file named only by its extension.
- Fixed an issue where renaming a file from Properties changed its extension when extensions were hidden.
- Fixed an issue where changing only the capitalization of an extension showed the extension warning.
- Fixed an issue where changing only the capitalization of a name made the item briefly disappear.
- Fixed an issue where a tag could have the same name as another tag if it ended with a space.
- Fixed an issue where typing to jump to an item in the Details layout didn't scroll to it.
- Fixed an issue where rows in the Compact size were taller than the selection checkbox.
- Fixed an issue where switching back to a tab in the Grid layout froze the app after new files were added.
- Fixed an issue where a tab could get stuck after being dragged onto another tab.
- Fixed an issue where sidebar items stayed highlighted after a quick click.
- Fixed an issue where text files that aren't UTF-8 showed garbled text in the preview pane.
- Fixed an issue where cancelling a repository clone left a partial folder behind.
- Fixed an issue where the title bar drag area wasn't updated after moving the window to a display with different scaling.
- Fixed an issue where an old log file wasn't deleted after updating.
- Fixed a memory leak that occurred while a folder was open.
- Fixed a crash that occurred when closing Files.
- Fixed a crash that occurred when opening Files again while it was still starting.

## Conclusion

As always, we appreciate your feedback and suggestions on how to improve Files. You can reach us on [Discord](https://discord.gg/files) and on [GitHub](https://github.com/files-community/Files/).

Thank you for using Files! 😊

---

Download Files Preview from the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) | Sponsor us on [GitHub](/sponsor)
