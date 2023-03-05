> Basic
* `date`<br/>
* `cal`<br/>
* `df -h`<br/>
* `free -h`<br/>
* `exit`<br/>
* `pwd`<br/>
* `cd .`<br/>
* `cd ..`<br/>
* `cd`<br/>
* `cd ~`<br/>
* `cd /`<br/>
* `cd ~username`<br/>
* `cd -`<br/>
> List
* `ls -a` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- list all files including hidden files<br/>
* `ls -A` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- same as previos but skips listing the current and parent directory<br/>
* `ls -h` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- human readable<br/>
* `ls -l` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- long format<br/>
* `ls -r` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- reverse alphabetical order<br/>
* `ls -S` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- sort by size<br/>
* `ls -t` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- sort by modification time<br/>
* `ls -Alt` &nbsp;&nbsp;&nbsp; -- mix and sort by time modified<br/>
* `ls -Altr` &nbsp; -- mix and sort by time modified reversed<br/>
* `ls -AlS` &nbsp;&nbsp;&nbsp; -- mix and sort by size<br/>
* `ls -AlSr` &nbsp; -- mix and sort by size reversed<br/>
> Files and Directories
* `mkdir myDir1`<br/>
* `mkdir myDir2 myDir3`<br/>
* `cp myFile1 myDir1`<br/>
* `cp myFile2 myFile3 myDir1`<br/>
* `cp -i myFile1 myDir1` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- if myFile1 exists in destination than a prompt shows up <br/>
* `cp -r myDir1 myDir2` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- recursively copy subFolders within myDir1<br/>
* `mv myFile1 myDir1`<br/>
* `mv myFile2 myFile3 myDir1`<br/>
* `mv -i myFile1 myDir1` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- if myFile1 exists in destination than a prompt shows up <br/>
* `rm -r myDir1` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- recursively delete subdirectories<br/>
* `rm -i myDir1` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- interactively i.e. with prompt delete<br/>
* `rm -f myDir1` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- force delete i.e. opposite of interactive<br/>
* `rm -ri myDir1`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- recursively delete with prompt<br/>
* `rm -rf myDir1`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- recursively delete without prompt<br/>
* `rm -rf *.*`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- recursively delete current directory contents<br/>
* `touch file9.dat file99.dat file888.dat 888.dat file999.dat filexxx.dat File.dat file9999.dot`<br/>
* `ls file*` &nbsp; -- list all starting with file pattern<br/>
* `ls file*.dat` &nbsp; -- list all starting with file and ending with .dat pattern<br/>
* `ls file???.dat` &nbsp; -- list all having 3 characters after file<br/>
* `ls file[0-9][0-9][0-9].dat` &nbsp; -- list all having 3 digits after file<br/>
* `ls [[:upper:]]*.dat` &nbsp;&nbsp; -- list all starting with uppercase<br/>
* `ls *[![:digit:]].dat` &nbsp; -- list all not ending with a number<br/>
* `ls [[:alnum:]]*.dat` &nbsp; -- list all starting with alphanumeric<br/>
* `ls [[:alpha:]]*.dat` &nbsp; -- list all starting with alpha<br/>
* `ls [[:lower:]888]*.dat` &nbsp; -- list all starting with lowercase or ending with 888<br/>
> Hard and Symbolic Links
* `touch fun` -- can create hardlink only for files <br/> 
* `ln fun hardlink1`<br/>
* `ln fun hardlink2`<br/>
* `ls -li` -- inode numbers will be the same for original and hardlinks <br/> 
* `touch sun` -- can create softlinks for files and directories <br/>
* `ln -s sun softlink1`<br/>
* `ln -s sun softlink2`<br/>
* `ln -l`<br/>
* `rm sun`<br/>
* `ln -l` -- notice broken links<br/>
> Commands
* `type chmod` -- executable under usr/bin <br/> 
* `type cd` -- shell built-in <br/>
* `type ls` -- alias to another function 'ls --color=auto' <br/>
* `which ls` -- location of executables<br/>
* `which cd` -- not for location of shell built-ins/aliases so errors out<br/>
* `help cd` -- help for shell built-ins<br/> 
* `mkdir --help` -- help for executables<br/>
* `man ls` -- display programs manual<br/>
* `apropos partition` -- search manual pages for close match related commands<br/>
* `whatis ls` -- one liner description from manual page<br/>
* `info ls` -- GNU project equivalent of man pages<br/>
* `alias fooFunction='cd /usr; ls; cd-';` -- create custom command using alias command<br/>
* `fooFunction` -- invoke fooFunction<br/>
* `type fooFunction`<br/>
* `unalias fooFunction`<br/>
* `alias` -- see all aliases defined in the system<br/>
> Redirection
* `ls /usr/bin > ls-output.dat` -- redirecting output to file instead of default stdout i.e. screen<br/>
* `ls /someFolder 2> errors.dat` -- pipe output to standard display and errors to errors.dat
* `ls /someFolder 1> results.dat 2> errors.dat` -- pipe output to results.dat and errors to errors.dat
* `ls /someFolder &> log.dat` -- pipe output and errors to log.dat
* `> someFile.dat` -- empties if file exists or creates new. use with caution use touch instead for file creation
* `date >> now.dat` -- >> appends instead of overwriting
* `ls /someFolder &>> log.dat` -- pipe output and errors to log.dat (in append mode)
* `ls /someFolder 2> /dev/null` -- do nothing / silent / suppress / send to bit bucket i.e. /dev/null
* `cat file1.dat file2.dat` -- cats i.e. concatenates. takes i..n inputs files and pipes to stdout 
* `cat file1.dat` -- cats i.e. concatenates. takes one file and pipes to stdout 
* `cat file1.dat file2.dat > file3.dat` -- cats i.e. concatenates. takes inputs files and pipes to someFile3.dat
* `cat > newFile.dat` -- creates new file. what you type i.e. stdin gets pushed into newFile.dat
* `cat` -- collects keyboard input and echo back to screen on Ctrl-D (twice) i.e. collect from default and output to default
* `ls -l /usr/bin | less` -- | is the pipe operator. pipe output to less program
* `ls -l /usr/bin | sort | uniq | less` -- mix
<br/><br/>
* `wc myFile.dat` -- prints number of lines, words and size in bytes 
* `grep myPattern myFile` -- simple pattern match. myPattern can be regex
* `grep MYPATTERN myFile -i` -- ignore case
* `grep myPattern myFile -v` -- print all that does not match the pattern
* `ls /usr/bin | grep zip` -- grep with piped output
* `head -n 25 /var/log/messages` -- print first 25 lines of file (default is 10)
* `tail -n 25 /var/log/messages` -- print last 25 lines of file (default is 10)
* `tail -f /var/log/messages` -- tail file (default last 10 lines)
* `tail -f -n 25 /var/log/messages` -- mix<br/>
> Expansion
* `echo aha`
* `echo "preserve my white   spaces"`
* `echo $USER` -- parameter expansion
* `echo 'someText $USER $((2+2))` -- suppress expansion
* `echo "$USER total is \$5.00"` -- escape special character
* `printenv | less`
* `echo $((2 + 2))` -- arithmatic expansion
* `mkdir archives_{2010..2020}_{01..12}` -- brace expansion
* `ls -l $(which chmod)` -- command substitution. shortcut for directory listing without knowing actual location  
* `file $(ls -d /usr/bin/* | grep zip)` -- bit more complex command substitution<br/>
> Misc
* `clear`
* `history | less`
* `CTRL-A` -- move cursor to beginning of line
* `CTRL-E` -- move cursor to end of line
* `script myScript.dat` -- record an entire shell session and store in file
> Permissions
* `id`
* `vi /etc/passwd` -- list users
* `vi /etc/group` -- list groups
* `vi /etc/shadow` -- list password file
* `ls -al` <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `-` -- @ first character denotes regular file type  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `d` -- @ first character denotes directory type  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `l` -- first character denotes symbolic link file type  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `r` -- for files: allows read   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `w` -- for files: allows write but no renaming or delete (unless allowed at directory level)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `x` -- for files: allows execute for script files ('r' must also be set)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `r` -- for directories: allows directory contents listing ('x' must also be set)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `w` -- for directories: allows files to be created/renamed/deleted ('x' must also be set)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `x` -- for directories: allows a directory to be entered<br/>
* `chmod 755 mySpecialFile.dat` -- set permissions using octal
* `chmod 755 mySpecialDir.dat` -- set permission using octal
* `chmod symbolic_notation mySpecialFileorDir` -- set permission using symbolic notation
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `u` -- user i.e. owner
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `g` -- group
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `o` -- others i.e. world
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `a` -- all combined
* `chmod u+x mySpecialFileOrDir` -- add execute permissions to owner
* `chmod u-x mySpecialFileOrDir` -- remove execute permissions from owner
* `chmod a+x mySpecialFileOrDir` -- add execute permissions to all
* `chmod +x mySpecialFileOrDir` -- add execute permissions to all
* `chmod o-rw mySpecialFileOrDir` -- remove read/execute permissions from others
* `chmod go=rw mySpecialFileOrDir` -- set read/execute permissions to group and others
* `chmod u+x,go=rw mySpecialFileOrDir` -- mix
<br/><br/>
* `umask` -- default value. if default mode is rw-rw-rw- then say umask of 0022 (000010010) will negate the original bits 
* `umask 0002` -- set to a different value than defaults of the distribution
<br/><br/>
* `su user` -- start shell as another user
* `su -l user` -- start shell as another user. -l loads the user's env and working dir is changed to user's home dir
* `su` -- short for su superuser i.e. su root
* `su -` -- short of su -l superuser i.e. su -l root
* `sudo someScript` -- regular user can run someScript if configured by admin i.e. superuser in sudoers file 
* `sudo -l` -- sudo privileges granted to current user
<br/><br/>
* steps to grant sudo access to an user i.e. to execute all administrative commands
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `visudo` -- as root open the /etc/sudoers file and locate wheel group that grants sudo access
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod --append -G wheel username` -- add user to the wheel group
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `id username` -- verification step. now the user will be able to execeute all admin commands
<br/><br/>
* steps to grant unprivileged users to run select administrative commands
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `mkdir -p /etc/sudoers.d/` -- create new directory
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `visudo -f /etc/sudoers.d/username` -- create new file in directory
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `username ALL=(root) /usr/bin/yum` -- adding permission to run yum
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `username ALL=(root) /usr/bin/yum, /sbin/useradd` -- adding multiple permissions
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `visudo -c /etc/sudoers.d/username` -- validate user specific sudoers file
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `visudo -c` -- validate all sudoer config files
<br/><br/>
* `chown bob someFile.dat` -- changes owner from current owner to user bob
* `chown bob:users someFile.dat` -- same as above plus group owner to users
* `chown :admins someFile.dat` -- changes group owner to admins and file owner is unchanged
* `chown bob: someFile.dat` -- changes file owner from current to bob and changes group owner to login group of bob
<br/><br/>
* `useradd userName`
* `userdel userName`
* `passwd` -- to change the password for current user
* `passwd userName` -- to change the password for a particular user as root user
* `groupadd groupName`
* `groupmod --new-name oldGrpName newGrpName`  
* `groupdel groupName`
* `chage -l username` -- password reset/expiry information
* `id` -- info of current user
* `id username` -- info of username
* `usermod [options] username` -- some options below <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -d /var/www/ username` -- modify home directory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -e 2022-10-30 username` -- modify password expiry  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -g newPrimaryGroup username` -- modify primary group  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -G addtlnSuppGroup username` -- add secondary group (but removes existing)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -aG addtlnSuppGroup username` -- add secondary group (appends instead of overriding) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -c "FirstName LastName" username` -- add comment<br/> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -l newUserName oldUserName` -- change loginname<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `usermod -L username` -- lock a user<br/><br/>
* example steps to create a common shareable folder between users
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `mkdir /usr/local/share/Music` -- create new dir
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `groupadd music` -- create new group whose members can access
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `chown :music /usr/local/share/Music` -- associate new group
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `chmod 775 /usr/local/share/Music` -- ensure group members have read and write access
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `chmod g+s /usr/local/share/Music` -- setgid on dir to ensure files/subfolders get created with owner as 'music' 
> Processes
* `ps` -- process(es) associated with the current terminal session
* `ps x | less` -- show all processes<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `R` -- Running<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `S` -- Sleeping...waiting for an event such as a keystroke or a network packet<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `D` -- Uninterruptible sleep...waiting for I/O such as a disk drive<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `T` -- Stopped...the process has been instructed to be stopped<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `Z` -- A defunct or a zombie process<br/>
* `ps aux | less` -- show all processes with more detailed info<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `USER` -- User ID of the owner of the process<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `%CPU` -- CPU Usage<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `%MEM` -- Memory Usage<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `VSZ` -- Virtual Memory size<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `RSS` -- Resident set size. This is the amount of physical memory (RAM) used by process in kilobytes<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `START` -- Time when the process started<br/>
* `top` -- dynamic / 2 part system summary followed by a table of processes sorted by CPU activity
* `top &` -- run in the background by adding a '&' at the end
* `jobs` -- will show the 'top' job running in the background
* `fg %1` -- will bring the 'top' job to the foreground
* `Ctrl-C` -- will terminate the process
* `Ctrl-Z` -- will stop the foreground process instead of terminating and following step will start in the background
* `bg %1` -- start the stopped process in the background
* `kill PID` -- kill a process (note: kill doesn't actually kill but sends signals to the programs - signal types below)
* `kill -signal PID` -- kill a process 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `2` -- Interrupt - same as Ctrl-C
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `9` -- Force Kill (terminated by kernel instead of the process so proper cleanup may not occur) 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `19` -- Stop (stopped by kernel and not the process)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `20` -- Stop - same as Ctrl-Z (stop by process / process may choose to ignore)
* `killall name...` -- send kill command to multiple processes matching a program name
* `sudo halt` or `sudo shutdown -h now` 
* `sudo poweroff`
* `sudo reboot` or `sudo shutdown -h now`
* `sudo shutdown` 
* `man shutdown` -- you can specify more options with shutdown like delayed shutdown, etc - check man page
> Environment
* `env` or `printenv`  -- print all environment variables
* `set` -- print both environment and shell variables<br/>
* `printenv USER` -- print a specific variable<br/>
* `echo $HOME` -- print a specific variable<br/>
* `alias` -- to print aliases since printenv and set do not spit out aliases <br/>
* Start up / Environment configuration files read <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi /etc/profile` -- by Interactive i.e. Login Shells - global config script that applies to all users<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi ~/.bash_profile` -- by Interactive i.e. Login Shells - specific to a user - can extend or override global settings<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi ~/.bash_login` -- by Interactive i.e. Login Shell - read if .bash_profile is not found<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi ~/.profile` -- by Interactive i.e. Login Shells - read if neither .bash_profile or bash_login is found<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi /etc/bash.bashrc` -- by Non Interactive i.e. Non Login Shell - global config script that applies to all users<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `vi ~/.bashrc` -- Non Interactive i.e. Non Login Shells - specific to a user - can extend or override global settings<br/>
* `source ~/.bash_profile` or `source ~/.bashrc`  -- entries to take effect immediately<br/>
> Vi Cheatsheet
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 
* ``  -- 




