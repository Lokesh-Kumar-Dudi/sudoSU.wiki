# Uploading Files

This page is about the browser version of sudoSU, started with `docker compose up --build` and opened at <http://localhost:6080>.

The **Files** panel on the right of the page moves files between your computer and sudoSU. The *Files* button at the top right shows or hides it.

## Where files go

The panel has two top-level folders. Both are ordinary folders on your computer, next to `docker-compose.yml`:

| In the browser | In the app | On your computer | Use it for |
|---|---|---|---|
| `data` | Uploads | `./data` | Files that do not belong to a project |
| `projects` | Projects | `./projects` | One sub-folder per project |

Files stay there when the container is stopped or rebuilt. You can also copy files straight into these folders; they appear in the panel within a few seconds. For very large files on the same computer this is the quickest way.

## Uploading

1. Open the destination folder in the panel. Uploads always go to the folder shown at the top of the panel. If a project is open in the app, the panel starts in that project.
2. Then do one of these:
   * Drop files or whole folders anywhere on the page.
   * Click **Upload files** and choose one or more files.
   * Click **Upload folder** and choose a folder. Its sub-folders are kept.
3. Watch the progress at the bottom of the panel. **Cancel** stops the current file and drops the rest of the queue. Files that are already finished stay.

**New folder** creates a folder inside the one shown. Nothing can be uploaded to the top level (*Files*), so open `data` or `projects` first.

If a file with the same name exists, you are asked whether to replace or skip it, for that file or for all of them.

## Using uploaded files as input

* **In the browser:** open a folder and click **Use this folder as input**.
* **In the app:** tick files or folders in its Files panel. A ticked folder stands for every `.su`, `.segy` and `.sgy` file in it and its sub-folders, including files added later.

Then pick a command and press **Run**. SEG-Y files have to be converted with `segyread` first: use **Convert to SU…** on the Home tab.

## Downloading results

Click a file in the browser's Files panel to download it, or take it from `./data` or `./projects` on your computer.

The panel cannot delete or rename files. Do that in the folders on your computer.

## How it works

* Files are sent one at a time to the sudoSU container, not to any outside service.
* A file appears under its own name only once it has arrived completely. An interrupted upload leaves no partial file behind, but it cannot be resumed and has to be sent again.
* There is no fixed size limit. An upload is refused if it would leave less than 256 MB of free disk space.
* Hidden files (names starting with a dot, such as `.DS_Store`) and empty folders are skipped.
* If `VNC_PASSWORD` is set, you have to log in before you can list, upload or download anything.

## Uploading from a script

Without a password, a file can be sent with `curl`:

    curl -T line1.su "http://localhost:6080/api/files?path=data/line1.su"

Add `&overwrite=1` to replace an existing file. Encode special characters in the path, for example a space as `%20`.

## Problems

| Message | What to do |
|---|---|
| This file already exists | Choose *Replace*, or upload to another folder |
| Not enough disk space | Free some space on the disk, or in Docker's disk image |
| This name cannot be used | Rename the file: no leading dot, backslash or control characters, and at most 255 bytes |
| Log in first | The container was restarted; reload the page and log in |
| Unknown host name | You opened the page under a name other than `localhost`. Add it to `SUDOSU_ALLOWED_HOSTS`, or set `VNC_PASSWORD` |
| Permission denied | The container cannot write to `./data` or `./projects`; check who owns these folders |
