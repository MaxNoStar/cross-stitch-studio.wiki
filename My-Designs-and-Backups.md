# My Designs and Backups

**My Designs** holds the designs you've saved. It is also where you back up, restore and open design files.

![My Designs](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/my-designs.png)

## Saving a design

In the Designer, click **Save**. The app says *Saved "Title" to My Designs*.

- The first save adds the design to the top of the list.
- Later saves update the same entry. They do not make a copy.
- To keep a separate version, use **Copy** in My Designs, or change the title and start a new design from it.

The Designer also **autosaves** the design on the canvas, so it is still there next time you open the app. Autosave keeps only the one design you're working on. Use **Save** for everything you want to keep.

## Saved designs

Each card shows a picture, the title, the size in stitches and the date it was saved.

| Button | What it does |
|---|---|
| **Open** (or click the picture) | Opens the design in the Designer |
| **Copy** | Makes a copy called "Title (copy)" |
| **File** | Downloads the design as a `.json` file to share or keep |
| **Delete** | Removes it from My Designs, after asking. This can't be undone. |

Opening a design replaces whatever is on the Designer canvas, and clears undo history. Save the current design first if you want to keep it.

## Buttons at the top

| Button | What it does |
|---|---|
| **New blank design** | Opens the New design dialog. See [Designer Overview](Designer-Overview#new-design-dialog). |
| **Back up all designs** | Downloads every saved design, plus the design on the Designer canvas, as one file |
| **Restore a backup…** | Brings designs back from a backup file |
| **Open a design file…** | Opens a single design file someone shared with you |

## Why backups matter

> Designs are saved only in this browser on this device.

They are kept in your browser's local storage, not in the cloud. That means:

- **Clearing browsing data** (cookies and site data) deletes them.
- **Safari may delete them** if you don't visit the app for a while. Its storage rules clear site data after several weeks without use.
- **Private or incognito windows** forget everything when you close them.
- **Other browsers and computers can't see them.** The online and downloaded versions of the app also keep separate designs.

My Designs shows the date of your last backup, or "Not backed up yet".

## Backing up

1. Click **Back up all designs**.
2. A file called `Cross Stitch Studio backup YYYY-MM-DD.json` is downloaded.
3. Keep it somewhere safe: a cloud drive, email it to yourself, or a USB stick.

If the Designer canvas has stitches that haven't been saved, they are included as "(unsaved canvas)".

Back up after any big session, and before clearing your browser or changing computers.

## Restoring

1. Click **Restore a backup…** and choose the backup file.
2. Designs from the backup are added to My Designs. Designs that are already there are skipped, so nothing is duplicated or overwritten. The app says how many were restored and how many were already there.

You can restore the same backup in another browser or on another computer to move your designs there.

## Opening a shared design

Click **Open a design file…** and choose a `.json` design file, for example one a friend exported with **Export → Design file**. It is added to My Designs and opened in the Designer.

**Restore a backup…** and **Open a design file…** both accept either kind of file, so you don't need to worry about which button you use. If the file isn't a Cross Stitch Studio file, the app says so.

## If saving fails

If you see *Could not save in this browser (storage is full or blocked)*:

- Your browser may be blocking site storage, which is common in private windows or with strict privacy settings. Allow storage for the site, or use the downloaded version of the app.
- Storage may be full. Back up, then delete designs you no longer need.
- Meanwhile, use **Export → Design file** to keep a copy of the design you're working on.
