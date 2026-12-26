Commands used: `cd, ls, cat`

1. Logged into `ssh` using port 2220
2. Use `cd` to go into the `inhere` directors
3. Used `ls` to view all files
4. Tried `file *` to view all the files, however the names were cropped out due to starting with a hyphen
```
bandit4@bandit:~/inhere$ file *
file: Cannot open `ile00' (No such file or directory)
file: Cannot open `ile01' (No such file or directory)
file: Cannot open `ile02' (No such file or directory)
file: Cannot open `ile03' (No such file or directory)
file: Cannot open `ile04' (No such file or directory)
file: Cannot open `ile05' (No such file or directory)
file: Cannot open `ile06' (No such file or directory)
file: Cannot open `ile07' (No such file or directory)
file: Cannot open `ile08' (No such file or directory)
file: Cannot open `ile09' (No such file or directory)
```
4. Used `file ./*` to fix the issue
