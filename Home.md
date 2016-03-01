## Editing The Theme

* The layouts and views directories are not used
* The apps directory can be removed - it has content specific to SeaGrid.
* Nearly all edits will be made in the partials directory
** changes in header.*.php and footer.*.php are global
** template.blade.php is the home page
* To add a new page
** set the href (for example line 36 of header.*.php) to pages/<name of new page>
** create a file in partials named <name of new page>.blade.php

