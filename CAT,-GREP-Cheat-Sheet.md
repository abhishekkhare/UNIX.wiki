### cat - Concatenate and print the content of files.

- cat fileName -> Display the content of the file.
- cat *.txt -> display content of all txt files.
- cat sample.txt sample1.txt > sample2.txt -> concatenate two files.
- variable_content = 'cat sample.txt' -> To put content of a file in a variable.
- cat -n fileName -> Showing line numbers
- cat -v fileName -> shows all non-printing characters, except for line feed and tab
- cat fileName|more -> file having large number of content that won’t fit in output terminal and screen scrolls up very fast, we can use parameters more.
- cat -e fileName -> -e option that ‘$‘ is shows at the end of line

### grep - Globally Search a Regular Expression and Print

- grep "expression" fileName ->  returns all the lines that contain a string matching the expression in the file "file".
-  grep ab * -> find ab in all files in the current directory.
- grep -i "expression" fileName ->  returns all the lines that contain a string matching the expression(**Case Insensitive**) in the file "file".
- grep -w "expression" * -> full word search
- grep -A <N> "expression" * -> Show N lines after the match
- grep -B <N> "expression" * -> Show N lines before the match
- grep -C <N> "expression" * -> Show N lines around the match
- grep  -R "expression" * - > Recursively look into the sub directories.
- grep  -v "expression" * - > invert-match - Selected lines are those not matching any of the specified patterns.
- grep  -c "expression" fileName -> Only a count of selected lines is written to standard output.
