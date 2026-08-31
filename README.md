# Linux_practice
Without any VM, We can get the linux machine thorugh the github. 

commands:

grep: text filter tool

grep "test to search" <filename>
grep -c "sp. text" <filename>  -> to count
grep -r "test to search" <directory>

-i for case sensitive
-v for invert match means to search the lines that don't have the sp. word
-E to search multi test (Use modern regex features like OR (|) logic without messy escaping.)
-n find the no. of the line
-r Search for a term inside all files in a folder and its subfolders.

Find: is to find the file or directory in the system directory. 

find [starting_directory] [matching_criteria] [action]

find . -name "filename.log"
-iname -> for case sensitive

find . -type d -name "file/dir. name"
-type f -> to find the regular files

find / -type f -size +1G
G-gigabyte | M-Megabyte | k-kilobyte

find . -type f -mtime -2
-mtime -> for days
-amin -> for min

find /tmp -type f -mtime +7 -delete -> delete  the files automatically
find . -type f -exec chmod 755 {} + -> to set all dir. to 755

find . -type f -name "*.py" -exec grep "todo {} +
