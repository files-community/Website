---
title: Announcing Files v4.4.1
description: Announcing Files Preview v4.4.1 for users of the preview version.
thumbnail: /blog-resources/v4-4-1/Hero.webp
date: 12/13/2026
author: files-community
---

Today we are releasing **Files Preview v4.4.1** for users of the preview version.

An update icon should be displayed in the top right corner of the app for existing users, while new users can get started from our [download](/download/) page. Additionally, you can help support the project by purchasing Files on the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) or by sponsoring us on [GitHub](/sponsor). Your support is greatly appreciated but entirely optional.

## Contents

- [What's new in Files v4.4.1](#whats-new-in-files-v441)
  - [Calculate folder sizes action](#calculate-folder-sizes-action)
  - [Folder names in the address bar](#folder-names-in-the-address-bar)
- [Fixes](#fixes)

## What's new in Files v4.4.1

### Calculate folder sizes action

A new **Calculate folder sizes** action calculates the size of every folder in the current folder at once, the same as clicking **View size** on each one. It is available from the Command Palette and can be assigned a custom shortcut. (Thanks @yair100!)

### Folder names in the address bar

The address bar now shows the name of Recycle Bin, This PC and Network instead of their shell path. You can also type the name of Recycle Bin, This PC, Network, Desktop, Downloads, Documents, Pictures, Music or Videos in the address bar to open it, in the language of the app. (Thanks @lucas-thiebaut!)

## Fixes

- Fixed an issue where selecting many items at once froze the app.
- Fixed an issue where changing the sort option cleared the selected items.
- Fixed an issue where sorting by tag didn't follow the order of the tags list.
- Fixed an issue where the tags of an item were shown in the order they were added instead of the order of the tags list.
- Fixed an issue where a tag without a name hid the other tags in the sidebar and broke tag search.
- Fixed an issue where sorting by name didn't match File Explorer for Chinese names.
- Fixed an issue where the selection in the Columns layout was lost when switching tabs.
- Fixed an issue where the first column became the active one after switching tabs in the Columns layout.
- Fixed an issue where double clicking a file in a parent column didn't open it when the columns were scrolled.
- Fixed an issue where renaming a folder in the Columns layout broke its open column.
- Fixed an issue where the horizontal mouse wheel scrolled a column vertically in the Columns layout.
- Fixed an issue where the Info pane showed "No item selected" in the Columns layout.
- Fixed an issue where the Info pane showed the item count of the current folder for a selected folder.
- Fixed an issue where the End key didn't scroll to the last item in the Details layout.
- Fixed an issue where items added while a folder was loading weren't displayed.
- Fixed an issue where double clicking empty space navigated up in the wrong pane.
- Fixed an issue where pressing Ctrl + Tab while renaming an item replaced its name with a tab character.
- Fixed an issue where renaming an item could change the capitalization of its name.
- Fixed an issue where the rename box got stuck after the item was deleted.
- Fixed an issue where the chevrons in the address bar pointed the wrong way in right-to-left languages.
- Fixed an issue where the first Down key skipped the first item in the address bar chevron menus.
- Fixed an issue where the Omnibar stayed focused after focus moved to a dialog or another menu.
- Fixed an issue where dragging items from an archive to the address bar moved them out of the archive instead of copying them.
- Fixed an issue where archives couldn't be opened when a folder in their path had an archive extension in its name.
- Fixed an issue where archives with invalid characters in their entry names couldn't be extracted.
- Fixed an issue where an archive entry with a parent path was shown as a folder leading outside the archive.
- Fixed an issue where the encoding selector was shown for archives that couldn't be read.
- Fixed an issue where **Open with** on an archive opened it in Files instead of showing the app picker.
- Fixed an issue where the user name and password in an FTP address weren't used when connecting.
- Fixed an issue where pinned network computers didn't show an icon in the sidebar.
- Fixed an issue where the preview of JFIF, TIF, JPE, DIB and WDP images was blurry.
- Fixed an issue where folder shortcuts couldn't be restored from the Recycle Bin.
- Fixed an issue where a shortcut that couldn't be read wasn't shown in the folder.
- Fixed an issue where a folder couldn't be opened when a date was outside the range of the calendar.
- Fixed an issue where a folder background image with a relative path wasn't shown.
- Fixed an issue where paths prefixed by PowerShell couldn't be opened from the command line.
- Fixed an issue where the Status Center and the drag caption showed folder names instead of their localized names.
- Fixed an issue where the Status Center counted deleted items twice.
- Fixed an issue where a removed permission entry stayed selected after the last entry was removed.
- Fixed a crash that occurred when the window was narrow in the root of a drive.
- Fixed a crash that occurred when the same item was listed more than once in a copy or move operation.
- Fixed a crash that occurred when the total size of the items in a folder was too large.
- Fixed a crash that occurred when opening the Tags settings with two tags that had the same id.
- Fixed crashes that occurred in the Omnibar, the Home page, the sidebar, the toolbar, the Git integration and the security properties.

## Conclusion

As always, we appreciate your feedback and suggestions on how to improve Files. You can reach us on [Discord](https://discord.gg/files) and on [GitHub](https://github.com/files-community/Files/).

Thank you for using Files! 😊

---

Download Files Preview from the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) | Sponsor us on [GitHub](/sponsor)
