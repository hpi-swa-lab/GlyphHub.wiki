If you have server changes, do this:

`git diff > PATCH_TEMP.diff; and git reset --hard; and git apply PATCH_TEMP.diff; and  git status`