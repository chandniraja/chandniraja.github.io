Minimal homepage redesign: files to copy into your chandniraja.github.io folder

1. In GitHub Desktop, choose Repository > Show in Finder (or Show in Explorer).
2. Copy the folders in this zip (_layouts, _pages, assets) into that folder.
   When asked, choose Replace. This only adds or overwrites these 7 files:
     _layouts/minimal.html        (new)
     assets/css/minimal.css       (new)
     _pages/lastmile.md           (new)
     _pages/about.md, _pages/datasets.md, _pages/teaching.md, _pages/404.md (updated)
3. Delete these 3 old files from the _pages folder. They are unused duplicates,
   and they would clash with the new pages:
     _pages/datasets.html
     _pages/teaching.html
     _pages/lastmile.html
4. Back in GitHub Desktop, check the changes, write a summary such as
   "Minimal homepage redesign", click Commit, then Push origin.
   The live site updates a minute or two after the push.
