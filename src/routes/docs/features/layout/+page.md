---
title: Layout
order: 7
---

The layout picker is where you can change the layout type and size for the current directory.

The **Layout** settings page lets you control how items are displayed across folders, offering a range of view modes, sorting behavior, and grouping options. Whether you prefer a Columns View or a Details View, this page helps you build your ideal browsing experience.

## Layout type

Choose from several layout modes based on your workflow or visual preferences:

- **Details**: Presents items in a Data Grid with resizable and reorderable columns. Ideal for viewing metadata at a glance.
- **List**: A minimalist column layout that shows each file's icon and name. Great for quick navigation through large directories.
- **Cards**: Displays larger icons and additional context such as file type or previews. A more visual and descriptive layout.
- **Grid**: Emphasizes icons and spacing, offering a visual overview that's perfect for images and media-heavy folders.
- **Columns**: Shows files and folders in a cascading column structure, with each directory level displayed in its own vertical pane.
- **Adaptive**: Automatically chooses the most suitable layout based on the folder's content type.

Unless the setting to sync layouts preferences is enabled, changing the layout from the layout picker will only apply to the current directory.

### Adaptive layout

Enabling this option will automatically select the best layout for the folder contents. It's important to note that this option is only available when syncing layouts preferences is off.

## Size

First introduced in v3.3, you can adjust the items to be bigger or smaller by using the size slider. This option isn't available for Tiles, but we're exploring different ideas and hope to add this option in the future.

## Show hidden items

This toggles hidden items on & off, it's worth noting that changing this toggle will also affect the option on the Settings page.

## Show file extensions

This toggles file extensions on & off. Like the option for hidden files, this toggle will also affect the option on the Settings page.

## Sync layout and sorting preferences across directories

Enabling this option ensures consistency across all folders. For example, if you switch one folder to Grid View, all other directories will automatically follow suit.

To customize individual folder views independently, simply toggle this setting off.

## Sorting and grouping

Items can be sorted and grouped by any column that's available in the [Details](#details-view) layout, including the file properties that Windows provides, such as the album of a song or the date a picture was taken. The **Sort by** and **Group by** menus, in the toolbar and in the context menu, list the options that suit the current location, and the remaining options are available from **More sort options** and **More groups**, which open a window with every option and a search box.

The options in the menus are based on the location being viewed:

- **Folders**: General options such as name, date modified, type and size.
- **Pictures**: Options such as date taken, dimensions and rating, when most of the items in a folder are pictures.
- **Videos**: Options such as length, dimensions and date recorded, when most of the items in a folder are videos.
- **Music**: Options such as artist, album and genre, when most of the items in a folder are music.
- **Recycle Bin**: Options such as original path and date deleted.
- **Libraries** and other Windows locations offer the options that Windows provides for them.
- **Git repositories** add options such as Git status, commit author and last commit date.

Date properties can be grouped by day, month or year, and items without a value are placed in their own group.

The default sort and group options for new folders can be set on the **Layout** settings page.

### Sort by

Choose the attribute used to order your items. The settings page lists the common options, such as name, date modified, date created, size, type and tag, followed by the file properties that Windows provides.

### Sort in descending order

Enable this to reverse the sorting direction (e.g., Z–A or newest first).

### Sort priority

Set the order in which folders and files appear:

- Sort folders before files
- Sort files before folders
- Sort files and folders together

### Group by

Organize your items into groups by any of the options available for sorting, or choose **None** to turn grouping off.

### Group in descending order

Groups items in descending order.

### Group by date unit

Customize the time interval used for grouping by date (e.g., day, month, year).

## Details view

The **Details** layout shows information about each item in columns. In addition to the tags, size, type, date modified and date created columns, any file property that Windows provides can be added as a column. For example, a music folder can show the artist, album and length of each track, and a photo folder can show the date taken and dimensions of each picture.

### Choosing columns

Right-click a column header to show or hide columns. The columns that suit the current location are listed first, and the others are under **More**. Select **More columns…** to open the **Choose columns** window, which lists every available column by category and includes a search box. The window also shows the columns in the current view, where they can be reordered, removed, or used to sort the items. The **Choose columns** window can also be opened from the [Command Palette](/docs/features/command-palette/).

![Choose columns window](/blog-resources/v4-4-0/ChooseColumns.webp)

### Reordering columns

Drag a column header to a new position to change the order of the columns. The order can also be changed by dragging the columns in the **Choose columns** window.

### Default columns

The columns shown by default in new folders can be set under **Columns** on the **Layout** settings page.

Note: To set different columns per folder, make sure **sync layout and sorting preferences** is turned off.

### Auto size columns to fit

When enabled, columns in **Details** layout are automatically resized to fit their contents so that long file names and other properties are not clipped by the default column widths.
