Q.  Search a file with specific name
* $ find ./GFG -name sample.txt or find –iname “MyCProg.c”
* $ find ./GFG -name *.txt   give all files which end .txt
* $ find ~ –empty  search empty files in home dir
* $ find ./GFG -perm 664  search by permissions

`$ grep -i unix examplefile.txt`
* this is line 1 UNIX UNIX
* this is line 2 unix
* this is line 3 Unix Unix
**Q. lists running processes**
`$ps –aux  or $ps ux`
`$sudo ps –a`
**Q. search for a particular Unix process using **
`$ps aux | grep firefox`  or  pidof firefox  output get PID(process id)
`$sudo ps aux | grep httpd` or `ps –ef |grep httpd`
**Q. Kill the process using PID**
`$ sudo kill 3486`  or $ sudo kill -9 3486 or #kill 3486
**Q. What is the pwd command? Current directory**
**Q.Write a command that will look for files with an extension "c", and has the occurrence of the string "apple" in it.**
`$ Find ./ -name "*.c" | xargs grep –i "apple"`
**Q. Write a command that will display all .txt files, including its individual permission.**
`ls -al *.txt`
`ls –lrt   showing sort by time in reverse order`
`ls /  root directory`
`ls ..  list parent directory`
`ls ~  list user’s home directory`
`ls –d $PWD/*   list files and directoris with full path`
`ls > out.txt   create a output file in current directory`
**Q.WC Command for word count**
`$ wc file.txt `  , for line#> `$wc –l file.txt`, for word#> `$wc –w file.txt`, for bytes> `$ wc –c file.txt`.
12  16  112  file.txt    here, 12 > line#, 16>word#, 112>bytes
**Q.Case insensitive search > you can force grep to ignore word case i.e match boo, Boo, BOO**
`$ grep -i “boo” /file`
**Q. Searching in all files recursively using grep –r**
`$ grep -r 'word' /path/to/file`
**Q. String count**
`$ grep -c 'go' /path/to/file`   output: 6
**Q. matching the line start with or end with a string**
`$ grep "^unix" geekfile.txt`
`$ grep "os$" geekfile.txt`
Note: grep –v for non match, -w force match words, -n line number
**Q. Search 2 different words**
`$ egrep -w 'word1|word2' /path/to/file`
**Q. Rename file main.c to main.bak**
`$ mv main.c main.bak`
`$ mv *.c bak`  move all c files to current bak subdirectory
`$ mv main.c def.h` /home/usr/rapid/  file to
**Q. Show first 10 lines of a file by head**
`$ head -n 5 /etc/passwd`
Q. Permissions of the file by chmod
`$chmod u=rwx,g=rx,o=r filename` not space, user, group, other respectively
`$chmod 754 filename` 4=read,2=write,1=execute,0= no permission 
Q. Revoke Permissions from group the file by chmod
`$chmod u-rwx filename`
Q. Combine 2 test files to another file:
`$ cat list1.txt list2.txt > todo.txt`
Q. Create a tar archive and extract
`$ tar cvf file.tar direname/` create
`$ gzip test.txt/` create *.gz file
`$ tar xvf file.tar direname` extract
`$ gzip –d test.txt.gz`  or `unzip test.zipextract`
Q. ssh command
`ssh –l jsmith remotehost.com`
Q. Disk space usage
`#df –k or df –h`  or `df – T`  bytes, GB, type of file system accordingly
Q. remove the file
`$ rm –i file or rm –r file`
Q. Copy and Move a file
`$mv –i f1.txt f2.txt`
`$cp –i f1.txt f2.txt`
Q. Displaying the fine 
`$cat –n /etc/log.conf`  with line number will display.
Q. Network interface or find IP address
`$ifconfig -a`
`$ifconfig eth0 up or ifconfig eth0 down`
Q. ping a remote host by sending 5 packets
`$ping –c 5 gmail.com`
Q. Install update and uninstall
`$yum install httpd, yum update httpd, yum remove httpd`
Q. download software, music, etc
`$wget url, wget –O saveasFilename url`

