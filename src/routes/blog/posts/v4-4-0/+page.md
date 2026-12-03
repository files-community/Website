---
title: Announcing Files v4.4
description: We're excited to announce the general availability of Files v4.4.
thumbnail: /blog-resources/v4-4-0/Hero.webp
date: 12/6/2026
author: files-community
---

Today we are releasing **Files v4.4** for all users. New users can grab it from our [download](/download/) page or the [Microsoft Store](ms-windows-store://pdp/?ProductId=9nghp3dx8hdx&cid=FilesWebsite). If you'd like to support the project, you can also [sponsor us on GitHub](/sponsor).

## Contents

- [What's new in Files v4.4](#whats-new-in-files-v44)
  - [More columns in the Details layout](#more-columns-in-the-details-layout)
  - [Reordering columns](#reordering-columns)
  - [Sorting and grouping by any column](#sorting-and-grouping-by-any-column)
  - [Options suited to each location](#options-suited-to-each-location)
  - [Updated layout icons](#updated-layout-icons)
  - [Folder aliases](#folder-aliases)
  - [Natural language search](#natural-language-search)
  - [Omnibar suggestions](#omnibar-suggestions)
  - [Reordering pinned items in the sidebar](#reordering-pinned-items-in-the-sidebar)
  - [Updated sidebar design](#updated-sidebar-design)
  - [Windows 11 context menu items](#windows-11-context-menu-items)
  - [Separate file and folder counts](#separate-file-and-folder-counts)
  - [Peeking with QuickLook](#peeking-with-quicklook)
  - [Preview pane improvements](#preview-pane-improvements)
  - [Faster startup](#faster-startup)
  - [Background server](#background-server)
  - [Smaller download size](#smaller-download-size)
- [Fixes](#fixes)

## What's new in Files v4.4

Files v4.4 brings a far more flexible Details layout, new ways to get around your folders, and a range of improvements to the sidebar, Omnibar, and context menu.

### More columns in the Details layout

The Details layout can now show any file property that Windows provides as a column, in addition to the columns that were already available. For example, a music folder can show the artist, album and length of each track, and a photo folder can show the date taken and dimensions of each picture. Columns are added from the new **Choose columns** window, which lists the available columns by category and includes a search box. The columns shown by default can be set in the Layout settings. (Thanks @yair100!)

<figure>
    <img src="/blog-resources/v4-4-0/ChooseColumns.webp" alt="Choose columns window" />
</figure>

### Reordering columns

Columns in the Details layout can now be arranged in any order by dragging a column header to a new position. The order can also be changed from the **Choose columns** window. (Thanks @yair100!)

### Sorting and grouping by any column

Items can now be sorted and grouped by any column, including the Windows property columns. For example, music can be grouped by album and sorted by track number. Date properties can be grouped by day, month or year, and items without a value are placed in their own group. The sort and group menus list the most relevant options, and the remaining ones are available from a window that opens from **More sort options** and **More groups**. (Thanks @yair100!)

### Options suited to each location

The sort and group menus now offer options based on the location being viewed. A folder that mostly contains pictures offers options such as date taken, dimensions and rating, while a music folder offers options such as artist, album and genre. Video folders, libraries and the Recycle Bin have their own options as well. (Thanks @yair100!)

<figure>
    <img src="/blog-resources/v4-4-0/SortOptions.webp" alt="Sort options in a pictures folder" />
</figure>

### Updated layout icons

The icons for the layout options have been updated. (Thanks @mdtauk!)

### Folder aliases

Folder aliases provide a quick way to jump to frequently used folders. Any folder can be assigned an alias, which is a short name that opens the folder from anywhere in Files when typed after **@** in the Omnibar. For example, assigning the alias `work` to a project folder means `@work` opens that folder. Aliases are created and managed under **Folder aliases** in the Folders settings, which includes a few built-in aliases for common folders, such as `@documents` and `@downloads`, to start with. (Thanks @yair100!)

<figure>
    <img src="/blog-resources/v4-4-0/FolderAliases.webp" alt="Folder alias suggestions in the Omnibar" />
</figure>

### Natural language search

Search in the Omnibar now supports everyday phrases such as "pdfs from last month over 5 mb" or "photos from july". The request is converted into search filters for file type, name, date, and size using the on-device language model included with Windows on Copilot+ PCs. This can be turned off under **Use natural language search** in the Folders settings. (Thanks @yair100!)

### Omnibar suggestions

The first suggestion in the Command Palette and search modes of the Omnibar is now selected automatically, so pressing Enter uses it without needing to select it first. Search now also includes a **Search for** suggestion at the top of the list. (Thanks @yair100!)

### Reordering pinned items in the sidebar

Pinned items in the sidebar can now be reordered by dragging them to a new position. Folders can also be dropped between pinned items to pin them at that position. (Thanks @kalmix!)

### Updated sidebar design

The sidebar has an updated design and is now displayed as a card with rounded corners, matching the rest of the app. Tooltips in the sidebar are now only shown when the item name is hidden. (Thanks @yair100 and @mdtauk!)

### Windows 11 context menu items

Context menu items added by apps such as Windows Terminal and PowerToys, and by cloud providers such as OneDrive, are now shown in the context menu, grouped by app. Items from the classic context menu remain under **Show more options**. (Thanks @hez2010!)

### Separate file and folder counts

A new **Item count format** option under **Show status bar** in the Appearance settings allows the status bar to show the number of files and folders separately instead of a single total item count. (Thanks @yair100!)

### Peeking with QuickLook

Holding the preview hotkey now shows the QuickLook preview only for as long as the key is held, and closes it when the key is released. Pressing the key briefly opens the preview as before. (Thanks @yair100!)

### Preview pane improvements

Previews in the preview pane now load more quickly and reliably. A loading indicator is displayed while a preview is being prepared, and a message is displayed if a preview isn't available. Rich text documents fall back to the built-in preview if the preview provided by another app fails to load. (Thanks @hez2010!)

### Faster startup

Files now starts faster. Cloud drives, libraries, WSL distributions, and the items in the New menu are now prepared in the background ahead of time. (Thanks @hez2010!)

### Background server

Settings, file tags, update checks, and the locations shown in the sidebar are now managed by a background process that is shared between all Files windows. This allows windows to stay in sync and lays the groundwork for further performance improvements. (Thanks @hez2010!)

### Smaller download size

The download size has been decreased. The app now uses the SQLite library included with Windows instead of bundling its own copy, and the web view used for previews and release notes no longer downloads optional browser components. (Thanks @yair100!)

## Fixes

- Fixed a potential race condition during launch.
- Fixed a crash that occurred when Files was opened from an invalid link.
- Fixed a crash that occurred when Files was activated while a folder in the Columns layout was loading.
- Fixed an issue where the window didn't close when it was closed by another app.
- Fixed an issue where hidden progress indicators were still animating.
- Fixed an issue where tooltips covered the caption buttons.
- Fixed an issue where pasting text in the Omnibar would sometimes close it.
- Fixed an issue where the Omnibar would sometimes get focus when resizing the window.
- Added a tooltip to the clear button in the Omnibar.
- Fixed an issue where the custom font wasn't applied to the Omnibar text and the Status Center.
- Fixed an issue where long paths were cut off in the address bar.
- Fixed an issue where tooltips in the Status Center were empty or showed the wrong text.
- Fixed an issue where reading folder details could block the app.
- Fixed an issue where a folder that was left while it was loading continued loading, and its changes appeared in the next folder.
- Fixed an issue where the arrow keys continued from the previous folder's position after opening a folder.
- Fixed an issue where clicking near the selection checkbox opened the selected items when opening items with a single click was enabled.
- Fixed a crash that occurred when pressing Enter with multiple files selected.
- Fixed an issue where columns in the Columns View weren't sized to fit item names.
- Fixed a crash that occurred when using Ctrl + mouse wheel to change the layout in search results.
- Fixed an issue where icons and thumbnails flickered when grouping by tags.
- Fixed an issue where the preview pane sometimes showed "No preview available" after right-clicking an item.
- Fixed an issue where the preview pane couldn't play a media file after it was renamed.
- Fixed a crash that occurred when previewing some Markdown files.
- Fixed an issue where the app froze when deleting a folder that contained a file in use by another app.
- Fixed a crash that occurred when the app using a file closed while Files was checking which app was using it.
- Fixed an issue where a renamed file kept its old type and size when its extension was changed.
- Fixed an issue where creating a shortcut from the **Create shortcut** dialog added the .lnk extension twice.
- Fixed an issue where deleted or moved alternate data streams were still displayed until the folder was refreshed.
- Fixed an issue where failures when changing the owner or permissions of an item weren't reported.
- Fixed a crash that occurred when a copy operation failed after switching tabs.
- Fixed a crash that occurred when setting an image as the lock screen background failed.
- Fixed an issue where the Tags widget on the Home page still showed deleted tags.
- Fixed an issue where every subfolder of an Autodesk drive was listed under Cloud Drives in the sidebar.
- Fixed an issue where credentials included in FTP addresses weren't used when connecting.
- Fixed crashes that occurred when closing a tab while it was navigating or loading.
- Fixed a crash that occurred when dragging items from some apps.
- Fixed crashes that could occur when opening tabs and folders.

## Contributors

Files is made possible through the collaborative efforts of the open-source community on GitHub. The following developers have contributed to this release:

- @0x5bfa
- @hez2010
- @hoshiizumiya
- @kalmix
- @Marouane-elfadli
- @mdtauk
- @nietus
- @theworker02
- @tinodin
- @workbysaran
- @yair100

## Conclusion

As always, we appreciate your feedback and suggestions on how to improve Files. You can reach us on [Discord](https://discord.gg/files) and on [GitHub](https://github.com/files-community/Files/).

Thank you for using Files! 😊

---

Download Files from the [Microsoft Store](ms-windows-store://pdp/?ProductId=9nghp3dx8hdx&cid=FilesWebsite) | Sponsor us on [GitHub](/sponsor)
