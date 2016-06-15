1. svn status -u
1. svn diff <filename>
2. svn commit -m "comment"
3. svn add <filename> --force ( forcefully add even if it exists - overwrite>
4. svn add <filename>
6. svn update 
7. svn revert <filename or directory>  -- recursive
8. svn propset svn:ignore "smf
config.local.php
phpfreechat" .

ignore multiple files and each should be in a new row. Do it in text and then copy in command line

9. Delete file and do svn update -- to get file from svn
10. svn propget -R svn:ignore .