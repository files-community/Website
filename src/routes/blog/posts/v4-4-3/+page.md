---
title: "Files v4.4.3: Improved natural sorting and less CPU use"
description: Numbered names now sort the way you expect, folder sizes use 50% less CPU, and Files uses far less CPU when it's sitting idle with many tabs open.
thumbnail: /blog-resources/v4-4-3/Hero.webp
date: 12/27/2026
author: files-community
---

Today we are releasing **Files Preview v4.4.3** for users of the preview version.

An update icon should be displayed in the top right corner of the app for existing users, while new users can get started from our [download](/download/) page. Additionally, you can help support the project by purchasing Files on the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) or by sponsoring us on [GitHub](/sponsor). Your support is greatly appreciated but entirely optional.

## Contents

- [What's new in Files v4.4.3](#whats-new-in-files-v443)
  - [Improved natural sorting](#improved-natural-sorting)
  - [Quicker folder sizes](#quicker-folder-sizes)
  - [Faster folders and less idle CPU](#faster-folders-and-less-idle-cpu)
- [Fixes](#fixes)

## What's new in Files v4.4.3

### Improved natural sorting

Names with numbers after a dot, like `ch.2` and `ch.10` or `v1.9` and `v1.10`, are now sorted by their numbers, even when file extensions are hidden. The Type column is sorted the same way, so "File 2" comes before "File 10". (Thanks @lucas-thiebaut!)

### Quicker folder sizes

Calculating folder sizes now uses about 50% less CPU than before, and keeping them up to date on screen takes about 95% less work, so Files stays responsive in large folders. When you use **Calculate folder size**, it now runs right away instead of waiting its turn. (Thanks @yair100!)

### Faster folders and less idle CPU

Files now uses up to 87% less CPU while it's sitting idle with many tabs open. Large folders open about 25% faster, Files starts about 30% faster, and the right-click menu opens about 15% faster when many folders are selected. (Thanks @yair100!)

## Fixes

- Fixed an issue where renaming an item was cancelled when another app created files in the same folder.
- Fixed an issue where typing a subfolder name in the address bar opened it in another window.
- Fixed an issue where a path pasted with quotes in the address bar opened in another window.
- Fixed an issue where an empty search showed results that couldn't be left from the address bar.
- Fixed an issue where opening shell:Libraries showed an internal path.
- Fixed an issue where folder sizes kept being calculated after leaving the folder.
- Fixed an issue where **Extract to** showed a truncated folder name when file extensions were hidden.
- Fixed an issue where archives with file names that aren't valid on Windows couldn't be extracted with a custom encoding.
- Fixed an issue where a newly created shortcut showed a size of 0 bytes until the folder was refreshed.
- Fixed an issue where the Details pane showed "No preview available" for some Git repositories.
- Fixed an issue where the Git status sometimes stayed out of date after a commit or checkout.

## Conclusion

As always, we appreciate your feedback and suggestions on how to improve Files. You can reach us on [Discord](https://discord.gg/files) and on [GitHub](https://github.com/files-community/Files/).

Thank you for using Files! 😊

---

Download Files Preview from the [Microsoft Store](ms-windows-store://pdp/?ProductId=9NSQD9PKV3SS&cid=FilesWebsite) | Sponsor us on [GitHub](/sponsor)
