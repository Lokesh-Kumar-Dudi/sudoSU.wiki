# Selecting Files to Process

Tick files in the app's Files panel. A ticked folder stands for every seismic file in it and its sub-folders, including files added later. **Clear** removes the selection.

New files appear by themselves. See [Uploading Files](Uploading-Files) for how to add your own.

# Converting SEG-Y Files

SEG-Y files have to be converted before other commands can use them.

1. Choose the file on the **Home** tab. Its textual, binary and trace headers are shown there.
2. Click **Convert to SU…**. This opens `segyread` with the file selected.
3. Click **Run**.

# Processing with SU Commands

1. Find a command in the **Commands** list on the left, by category or with the search box, and click it. It opens in a tab.
2. Fill in the parameters. Those marked with * are required. Empty fields use the default, shown in grey. The *Documentation* tab has the full SeisUnix text.
3. Check the **Output** name. `{name}` stands for the name of the input file without its extension, so each of several input files gets its own result. Results are written next to the input file unless the name contains a folder.
4. The command line is shown below the form. Click **Run** to execute it in the terminal, once for each input file.

**Reset** restores the defaults. Parameters missing from the form can be entered under *Extra arguments*. Commands that combine files need at least two selected files. Plotting commands open a window instead of writing a file.

# Creating Workflows

A workflow runs several commands in a row, each on the result of the one before. Workflows are saved in the open project.

1. Open a project.
2. Fill in the form of the first command and click **Add to workflow…**.
3. Enter a new name, or choose an existing workflow, and click **Add**.
4. Repeat this for the other commands, in the order they should run.

Each step names its output after its input. For example, `sugain` turns `line1.su` into `line1_gain.su`. Commands that read no input file or combine several cannot be part of a workflow.

# Processing with Workflows

1. Select the input files.
2. Open the **Workflows** tab on the left, select a workflow and click **Run**. It runs once for each input file and stops at the first error.

**Edit** opens the workflow in a text editor and **Delete** removes it.
