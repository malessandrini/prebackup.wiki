# First steps

Prebackup lets you scan "snapshots" of the directories you choose, and compare them with each other. A snapshot only contains information on the size of each directory and subdirectory, and its purpose is keeping track of the total size of the data you want to backup, comparing it over time to fine-tune the selection of directories you actually want to backup.

The first thing to do is selecting the "root directories" we want to compute the size of:

[[https://github.com/malessandrini/prebackup/blob/master/prebackup/docs/en/img01.png|alt=Selecting root directories]]

Here we selected three directories, `/etc`, `/var/lib` and `/home/michele`:

[[https://github.com/malessandrini/prebackup/blob/master/prebackup/docs/en/img02.png|alt=Selecting root directories]]

Now you can scan a snapshot of your root directories:

[[https://github.com/malessandrini/prebackup/blob/master/prebackup/docs/en/img03.png|alt=Scanning a new snapshot]]

This will take a while, in the end you have something like this:

[[https://github.com/malessandrini/prebackup/blob/master/prebackup/docs/en/img04.png|alt=Main window]]

In the "Current snapshot" box you can see the snapshot's summary (date and total size). In the tree view you can see the various sizes computed for each directory and subdirectory. The "file size" column lists the size of only the files contained in that directory's level, without subdirectories, while the "total size", more interesting, is the size of that directory with all its subdirectories (ignore the "diff size" for now). Here the tree is sorted by total size in descending order; click on the various headers to select the sorting you want.

Note the warning icon [[https://github.com/malessandrini/prebackup/blob/master/prebackup/res/Dialog-warning.png]] in the "state column" (icons can be different according to your desktop's theme): it means that some directories could not be scanned, likely because you don't have root permissions. Hover the mouse over the icon for an explanation.