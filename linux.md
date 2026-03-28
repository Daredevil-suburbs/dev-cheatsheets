# linux.md — Linux Command Reference

---

## Navigation

```bash
pwd                  # print current directory
cd -                 # go back to previous directory
ls -lAh              # long list, hidden files, human-readable sizes
tree -L 2            # directory tree, 2 levels deep
```

---

## Files & Directories

```bash
mkdir -p a/b/c               # create nested directories at once
cp -r src/ dst/              # recursive copy
mv file.txt ~/archive/       # move file
rm -rf dir/                  # delete directory and contents (careful)
ln -s /target /link          # create symbolic link
```

**Reading files**

```bash
cat file.txt                 # print entire file
less file.txt                # scrollable view (q to quit)
head -n 20 file.txt          # first 20 lines
tail -f /var/log/syslog      # follow live output
```

**Finding files**

```bash
find . -name "*.log"                   # by name
find / -type f -size +10M 2>/dev/null  # files over 10MB
find . -mtime -1                       # modified in last 24h
locate filename                        # fast index-based lookup
which python3                          # find executable path
```

---

## Text Processing

```bash
grep -rn "pattern" .          # recursive, show line numbers
grep -v "exclude" file.txt    # invert match
sed 's/old/new/g' file.txt    # replace all occurrences
awk '{print $1, $3}' file     # print columns 1 and 3
cut -d: -f1 /etc/passwd       # cut by delimiter, take field 1
sort -u file.txt              # sort and deduplicate
uniq -c                       # count consecutive duplicates
wc -l file.txt                # count lines
```

**Pipeline examples**

```bash
cat access.log | grep "404" | awk '{print $7}' | sort | uniq -c | sort -rn
# → top 404'd paths, sorted by frequency
```

---

## I/O Redirection

| Syntax | Effect |
|--------|--------|
| `cmd > file` | redirect stdout to file (overwrite) |
| `cmd >> file` | redirect stdout to file (append) |
| `cmd 2> file` | redirect stderr to file |
| `cmd &> file` | redirect both stdout and stderr |
| `cmd 2>/dev/null` | discard errors |
| `cmd1 \| cmd2` | pipe stdout of cmd1 into cmd2 |
| `cmd < file` | use file as stdin |

---

## Permissions

```bash
chmod 755 script.sh           # rwx for owner, rx for group/others
chmod +x script.sh            # add execute for all
chown user:group file.txt     # change owner and group
```

**Octal reference**

| Value | Permissions |
|-------|-------------|
| `7` | rwx |
| `6` | rw- |
| `5` | r-x |
| `4` | r-- |
| `0` | --- |

**SUID / GUID / Sticky bit**

```bash
chmod u+s binary      # set SUID — runs as file owner
chmod g+s dir/        # set GUID — new files inherit group
chmod +t /tmp         # sticky bit — only owner can delete
find / -perm -4000 2>/dev/null   # find all SUID binaries (useful in CTFs)
```

---

## Processes

```bash
ps aux                        # all running processes
ps aux | grep nginx           # filter by name
top / htop                    # interactive process viewer
kill -9 <PID>                 # force kill a process
killall nginx                 # kill all processes named nginx
jobs                          # list background jobs
bg %1                         # resume job 1 in background
fg %1                         # bring job 1 to foreground
nohup ./script.sh &           # run detached, survives terminal close
```

---

## Archiving & Compression

```bash
tar -czf archive.tar.gz dir/          # create gzip archive
tar -xzf archive.tar.gz               # extract gzip archive
tar -cjf archive.tar.bz2 dir/         # create bzip2 archive
tar -xjf archive.tar.bz2              # extract bzip2 archive
zip -r archive.zip dir/               # create zip
unzip archive.zip                     # extract zip
```

---

## System Info

```bash
uname -a                      # kernel and system info
hostname -I                   # IP addresses
df -h                         # disk usage, human-readable
du -sh dir/                   # size of a directory
free -h                       # memory usage
uptime                        # how long the system has been running
whoami                        # current user
id                            # current user's UID, GID, groups
env                           # print environment variables
```

---

## Useful Tricks

```bash
# run previous command as root
sudo !!

# create a quick backup of a file
cp file.conf{,.bak}

# watch a command re-run every 2 seconds
watch -n 2 df -h

# generate a random password
openssl rand -base64 16

# count files in a directory
ls | wc -l

# cat a file with a dash in the name
cat ./-filename

# cat a file with spaces in the name
cat "spaces in name.txt"
```
