 # sed-stream editor allows you to filter and transform text
Replacing one string with another in all files in the current directory:
These are for cases where you know that the directory contains only files and that you want to process all files.
Non recursive, files in this directory only:
 * sed -i 's/foo/bar/' *
 * perl -i -pe 's/foo/bar/' * 

