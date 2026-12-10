<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [redirect](#redirect)
  - [show stdout but redirect all to file](#show-stdout-but-redirect-all-to-file)
  - [get output with color code from stderr](#get-output-with-color-code-from-stderr)
- [time & date](#time--date)
  - [show date with timezone](#show-date-with-timezone)
  - [show cal](#show-cal)
  - [synchronize date and time with over ssh](#synchronize-date-and-time-with-over-ssh)
- [download and extract](#download-and-extract)
  - [check file without extract](#check-file-without-extract)
  - [extract `jar`](#extract-jar)
  - [recursive download](#recursive-download)
- [compress](#compress)
  - [zip package with dot-file](#zip-package-with-dot-file)
  - [remove dot-file without `skipping '..' '.'` issue](#remove-dot-file-without-skipping---issue)
- [show 256 colors](#show-256-colors)
- [commands](#commands)
  - [`ls`](#ls)
  - [PWD's secrets](#pwds-secrets)
  - [list the command startsWith](#list-the-command-startswith)
  - [fuzzy find for commands](#fuzzy-find-for-commands)
- [bulk commands](#bulk-commands)
  - [bulk rename](#bulk-rename)
  - [xargs rename](#xargs-rename)
  - [batch move](#batch-move)
  - [batch copy](#batch-copy)
  - [copy single file to multipule folders](#copy-single-file-to-multipule-folders)
- [ldapsearch](#ldapsearch)
  - [search specific user](#search-specific-user)
  - [check service account password strategy](#check-service-account-password-strategy)
  - [filter `DN` field only](#filter-dn-field-only)
  - [filter `SAMAccountName`, `uid` and `uidNumber` only](#filter-samaccountname-uid-and-uidnumber-only)
  - [filter particular group](#filter-particular-group)
  - [get userCertificates](#get-usercertificates)
- [others](#others)
  - [directory diff](#directory-diff)
  - [show some command periodically](#show-some-command-periodically)
  - [clear](#clear)
  - [use less as tail -f](#use-less-as-tail--f)
  - [netcat & nmap-ncat](#netcat--nmap-ncat)
  - [alternatives & update-alternatives](#alternatives--update-alternatives)
  - [polar clock](#polar-clock)
  - [take screenshots of websites from terminal](#take-screenshots-of-websites-from-terminal)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## redirect
### show stdout but redirect all to file

> [!NOTE|label:references:]
> - [redirect overview](https://askubuntu.com/a/731237)
>   ```bash
>             || visible in terminal ||   visible in file   || existing
>     SYNTAX  ||  STDOUT  |  STDERR  ||  STDOUT  |  STDERR  ||   FILE
>   ==========++==========+==========++==========+==========++===========
>       >     ||    no    |   yes    ||   yes    |    no    || overwrite
>       >>    ||    no    |   yes    ||   yes    |    no    ||  append
>             ||          |          ||          |          ||
>      2>     ||   yes    |    no    ||    no    |   yes    || overwrite
>      2>>    ||   yes    |    no    ||    no    |   yes    ||  append
>             ||          |          ||          |          ||
>      &>     ||    no    |    no    ||   yes    |   yes    || overwrite
>      &>>    ||    no    |    no    ||   yes    |   yes    ||  append
>             ||          |          ||          |          ||
>    | tee    ||   yes    |   yes    ||   yes    |    no    || overwrite
>    | tee -a ||   yes    |   yes    ||   yes    |    no    ||  append
>             ||          |          ||          |          ||
>    n.e. (*) ||   yes    |   yes    ||    no    |   yes    || overwrite
>    n.e. (*) ||   yes    |   yes    ||    no    |   yes    ||  append
>             ||          |          ||          |          ||
>   |& tee    ||   yes    |   yes    ||   yes    |   yes    || overwrite
>   |& tee -a ||   yes    |   yes    ||   yes    |   yes    ||  append
>   ```
> - [Redirect terminal output to file](https://askubuntu.com/a/1046032/92979)
> - [Bash: Redirect stdout and stderr](https://csatlas.com/bash-redirect-stdout-stderr/)
> - [show Command Output Redirection.pdf](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/configuration/xe-3se/cat3650/fundamentals-xe-3se-3650-book/cf-shw-cmd-out-redirect.pdf)
> - [3.6 Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
> - [* Beyond Linux From Scratch](https://www.linuxfromscratch.org/museum/blfs-museum/5.1/BLFS-5.1/index.html)
> - [How do I write standard error to a file while using "tee" with a pipe?](https://stackoverflow.com/a/692407/2940319)
>
> tips:
> - echo to stderr
>   ```bash
>   $ echo 'abcdefg' >/dev/null
>   $ echo 'abcdefg' >/dev/null >&2
>   abcdefg
>   ```

```bash
$ bash -c "echo a;bahs;echo b;bhas" >>file 2> >( tee -a file >&2 )
bash: line 1: bahs: command not found
bash: line 1: bhas: command not found

$ cat file
a
bash: line 1: bahs: command not found
b
bash: line 1: bhas: command not found
```

- stderr output with filter
  ```bash
  $ bash -c "echo a;bahs;echo b;bhas" >>file 2> >( tee -a file 2>&1 | grep -v bahs >&2 )
  bash: line 1: bhas: command not found
  # or
  $ rm -rf file; bash -c "echo a;bahs;echo b;bhas" >>file 2> >( tee -a file | grep -v bahs >&2 )
  bash: line 1: bhas: command not found

  $ cat file
  a
  bash: line 1: bahs: command not found
  b
  bash: line 1: bhas: command not found
  ```

- or
  ```bash
  $ bash -c "set -e; echo a;bahs;echo b;bhas" >>cmd.out 2> >( tee -a cmd.out >&2 )
  bash: line 1: bahs: command not found

  $ cat cmd.out
  a
  bash: line 1: bahs: command not found
  ```

### get output with color code from stderr
```bash
$ command kubecolor get pod 2> >(/opt/homebrew/opt/coreutils/libexec/gnubin/cat -v)
^[[31mE^[[0m^[[90;3m0317 14:50:30.321015^[[0m   19219 ^[[90;3mmemcache.go:287^[[0m] ^[[93m"Unhandled Error"^[[0m ^[[96merr^[[0m=^[[93m"couldn't get resource list for metrics.k8s.io/v1beta1: the server is currently unable to handle the request"^[[0m
^[[31mE^[[0m^[[90;3m0317 14:50:31.317212^[[0m   19219 ^[[90;3mmemcache.go:121^[[0m] ^[[93m"Unhandled Error"^[[0m ^[[96merr^[[0m=^[[93m"couldn't get resource list for metrics.k8s.io/v1beta1: the server is currently unable to handle the request"^[[0m
^[[31mE^[[0m^[[90;3m0317 14:50:31.440696^[[0m   19219 ^[[90;3mmemcache.go:121^[[0m] ^[[93m"Unhandled Error"^[[0m ^[[96merr^[[0m=^[[93m"couldn't get resource list for metrics.k8s.io/v1beta1: the server is currently unable to handle the request"^[[0m
^[[31mE^[[0m^[[90;3m0317 14:50:31.558730^[[0m   19219 ^[[90;3mmemcache.go:121^[[0m] ^[[93m"Unhandled Error"^[[0m ^[[96merr^[[0m=^[[93m"couldn't get resource list for metrics.k8s.io/v1beta1: the server is currently unable to handle the request"^[[0m
```

## time & date

> [!TIP|label:see also:]
> - [* iMarslo: date](../linux/util/date.md)
> - [* iMarslo: clock/date/time](./cmd.md#clocktimedate)

### [show date with timezone](https://unix.stackexchange.com/a/48104/29178)
```bash
# with quotes
$ TZ=':Asia/Shanghai' date

# or without quotes
$ TZ=America/Los_Angeles date
```

### show cal
```bash
$ cal -y

# or
$ cal -y |
      tr '\n' '|' |
      sed "s/^/ /;s/$/ /;s/ $(date +%e) / $(date +%e | sed 's/./#/g') /$(date +%m | sed s/^0//)" |
      tr '|' '\n'
                             2014
      January               February               March
Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa
          1  2  3  4                     1                     1
 5  6  7  8  9 10 11   2  3  4  5  6  7  8   2  3  4  5  6  7  8
12 13 14 15 16 17 18   9 10 11 12 13 14 15   9 10 11 12 13 14 15
19 20 21 22 23 24 25  16 17 18 19 20 21 22  16 17 ## 19 20 21 22
26 27 28 29 30 31     23 24 25 26 27 28     23 24 25 26 27 28 29
                                            30 31

       April                  May                   June
Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa
       1  2  3  4  5               1  2  3   1  2  3  4  5  6  7
 6  7  8  9 10 11 12   4  5  6  7  8  9 10   8  9 10 11 12 13 14
13 14 15 16 17 18 19  11 12 13 14 15 16 17  15 16 17 18 19 20 21
20 21 22 23 24 25 26  18 19 20 21 22 23 24  22 23 24 25 26 27 28
27 28 29 30           25 26 27 28 29 30 31  29 30


        July                 August              September
Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa
       1  2  3  4  5                  1  2      1  2  3  4  5  6
 6  7  8  9 10 11 12   3  4  5  6  7  8  9   7  8  9 10 11 12 13
13 14 15 16 17 18 19  10 11 12 13 14 15 16  14 15 16 17 18 19 20
20 21 22 23 24 25 26  17 18 19 20 21 22 23  21 22 23 24 25 26 27
27 28 29 30 31        24 25 26 27 28 29 30  28 29 30
                      31

      October               November              December
Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa
          1  2  3  4                     1      1  2  3  4  5  6
 5  6  7  8  9 10 11   2  3  4  5  6  7  8   7  8  9 10 11 12 13
12 13 14 15 16 17 18   9 10 11 12 13 14 15  14 15 16 17 18 19 20
19 20 21 22 23 24 25  16 17 18 19 20 21 22  21 22 23 24 25 26 27
26 27 28 29 30 31     23 24 25 26 27 28 29  28 29 30 31
                      30
```

### synchronize date and time with over ssh

> [!NOTE|label:inspired from:]
> - [commandlinefu.com](http://www.commandlinefu.com/commands/view/9153/synchronize-date-and-time-with-a-server-over-ssh))

```bash
$ date --set="$(ssh [username]@[sshserver] date)"
```

- verify
  ```bash
  $ date;
    ssh username@sshserver date;
    curl -fsSL "http://worldtimeapi.org/api/timezone/America/Los_Angeles" | jq -r .datetime
  Tue Apr  2 20:03:32 PDT 2024
  Tue Apr  2 20:03:33 PDT 2024
  2024-04-02T20:03:33.405227-07:00
  ```

## download and extract

> [!NOTE|label:references:]
> - [* see also: iMarslo: oneline command](./bash/sugar.md#oneline-commands)

- `*.gz`
  ```bash
  $ wget -O - http://example.com/a.gz | tar xz
  ```

- `*.zip`
  ```bash
  $ curl -fsSL https://services.gradle.org/distributions/gradle-4.7-all.zip | bsdtar xzf - -C <EXTRACT_PATH>

  # with password
  $ curl -fsSL \
         -u<user>:<passwd> \
         https://path/to/file.zip |
    bsdtar -xzf- --passphrase <PASSWD_OF_ZIP> - -C <EXTRACT_PATH>
  ```

- `*.tar.gz`
  ```bash
  $ curl -fsSL https://path/to/file.tar.gz | tar xzf - -C <EXTRACT_PATH>

  # example
  $ curl -fsSL -j -k \
         -H "Cookie: oraclelicense=accept-securebackup-cookie" \
         http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-linux-x64.tar.gz |
    tar xzf - -C '/opt/java'
  ```

### check file without extract
```bash
$ tar -Oxvf myfile.tgz path/to/my.sh | less
```

### extract `jar`
```bash
$ unzip <jar-name>.jar -d <target-folder>
```

- Delete files from JAR without unzip
  ```bash
  $ zip -d <jar-name>.jar <path/to/file.txt>
  ```

### [recursive download](https://www.gnu.org/software/wget/manual/html_node/Recursive-Download.html#Recursive-Download)

> [!TIP]
> references:
> - [download a directory and subdirectories using wget](https://www.baeldung.com/linux/wget-download-directory-subdirectories)
> - [wget(1) - Linux man page](https://linux.die.net/man/1/wget)
>
> params shortcuts :
>
> | SHORT PARAMS | LONG PARAMS             |
> |:------------:|-------------------------|
> |     `-r`     | `--recursive`           |
> |     `-m`     | `--mirror`              |
> |     `-l`     | `--level`               |
> |     `-k`     | `--convert-links`       |
> |     `-K`     | `--backup-converted`    |
> |     `-P`     | `--directory-prefix`    |
> |     `-nv`    | `--no-verbose`          |
> |     `-nc`    | `--no-clobber`          |
> |     `-nd`    | `--no-directories`      |
> |     `-nH`    | `--no-host-directories` |
> |     `-np`    | `--no-parent`           |
> |     `-x`     | `--force-directories`   |
> |     `-b`     | `--background`          |
> |     `-v`     | `--verbose`             |
> |     `-p`     | `--page-requisites`     |

```bash
$ wget --recursive                       \     # -r
       --user=admin                      \
       --password=admin                  \     # --ask-password
       --auth-no-challenge               \     # optional
       --no-host-directories             \     # -nH
       --no-parent                       \     # -np
       --reject '*.html*'                \
       --directory-prefix=./             \     # -P
       --include-directories=local-dir   \     # -I
  http://example.com/remote-dir

# or
$ wget --recursive                                   \    # -r
       --no-parent                                   \    # -np : will not crawl links in folders above the base of the URL
       --convert-links                               \    # -k  : convert links with the domain name to relative and uncrawled to absolute
       --random-wait --wait 3 --no-http-keep-alive   \    #       do not get banned
       --no-host-directories                         \    # -nH : do not create folders with the domain name
       --execute robots=off --user-agent=Mozilla/5.0 \    #       I AM A HUMAN!!!
       --level=inf --accept '*'                      \    # -l  : do not limit to 5 levels or common file formats
       --reject="index.html*"                        \    #       use this option if you need an exact mirror
       --cut-dirs=0                                  \    #       replace 0 with the number of folders in the path, 0 for the whole domain
  $URL
```

- mirror whole website
  ```bash
  $ wget -m https://www.baeldung.com/
  ```

#### download directly
```bash
$ wget -r -np -nH --cut-dirs=1 https://www.baeldung.com/linux
# or
$ wget -r --no-parent --no-host-directories --cut-dirs=1 https://www.baeldung.com/linux
```

- with level
  ```bash
  $ wget -r -np -l 2 https://www.baeldung.com/linux/
  # or
  $ wget -r --no-parent --level=2 https://www.baeldung.com/linux/
  ```

- with credentials
  - `.wgetrc`
    ```bash
    $ cat ~/.wgetrc
    user=admin
    password=admin
    ```
  - from cmd
    ```bash
    $ wget --user=admin --password=admin

    # or
    $ wget --user=admin --ask-password
    Password for user 'admin': admin
    ```
  - ignore credentials
    ```bash
    $ wget --no-check-certificate
    ```

- converting links for local viewing
  ```bash
  $ wget -r --no-parent --convert-links https://www.baeldung.com/linux/category/web
  ```

- switching off robot exclusion
  ```bash
  $ wget -r --level=1 --no-parent --convert-links -e robots=off -U="Mozilla"
  ```

## compress
### zip package with dot-file
- `.[^.]*`
  ```bash
  $ zip name.zip * .[^.]*'
  ```

- `shopt -s dotglob`

  > [!NOTE|label:references:]
  > - [imarslo : bash/bash](./bash/bash.html#options)

  ```bash
  $ shopt -s dotglob
  $ zip name.zip *
  ```

- `.`
  ```bash
  $ zip -r name.zip .
  ```

### remove dot-file without `skipping '..' '.'` issue

> [!NOTE|label:references:]
> - [imarslo : bash/bash](./bash/bash.html#options)
> - turn `dotglob` off
>   ```bash
>   $ shopt -u dotglob
>   ```

- [`shopt -s dotglob`](https://unix.stackexchange.com/a/289393/29179)
  ```bash
  $ shopt -s dotglob
  $ rm [-rf] *
  ```

- `.[^.]*`
  ```bash
  $ rm [-rf] .[^.]*
  ```

- [`.[!.]*`](https://unix.stackexchange.com/a/310951/29178)
  ```bash
  $ rm [-rf] .[!.]*
  ```

- [`.??*`](https://unix.stackexchange.com/a/310763/29178)
  ```bash
  $ rm [-rf] .??*
  ```

- [copy all including hidden files](https://www.commandlinefu.com/commands/view/9918/copy-all-files-including-hidden-files-recursively-without-traversing-backward)
  ```bash
  $ cp -r * .??* /dest
  ```

## show 256 colors

> [!TIP]
> see also:
> - [imarslo : cheatsheet/colors](colors.html)
> - [imarslo : cheatsheet/tricky.html#highlight-output](tricky.html#highlight-output)

```bash
$ for i in {0..255}; do echo -e "\e[38;05;${i}m${i}"; done | column -c 80 -s ' '; echo -e "\e[m"
# or
$ yes "$(seq 1 255)" | while read i; do printf "\x1b[48;5;${i}m\n"; sleep .01; done

# or: https://www.commandlinefu.com/commands/view/5879/show-numerical-values-for-each-of-the-256-colors-in-bash
$ for code in {0..255}; do echo -e "\e[38;05;${code}m $code: Test"; done)

# or: https://www.commandlinefu.com/commands/view/6138/show-numerical-values-for-each-of-the-256-colors-in-bash
$ for i in {0..255}; do echo -e "\e[38;05;${i}m${i}"; done | column -c 80 -s ' '; echo -e "\e[m"

# or: https://www.commandlinefu.com/commands/view/11759/show-numerical-values-for-each-of-the-256-colors-in-bash-for-bold-and-normal-fonts
$ for code in $(seq -w 0 255); do for attr in 0 1; do printf "%s-%03s %bTest%b\n" "${attr}" "${code}" "\e[${attr};38;05;${code}m" "\e[m"; done; done | column -c $((COLUMNS*2))
# better version
$ for code in $(seq -w 0 255); do for attr in 0 1; do printf "%b%s-%03s%b\n"  "\e[${attr};38;05;${code}m" "${attr}" "${code}" "\e[m"; done; done | column -c $((COLUMNS*3))

# .. zsh ..
# or: https://www.commandlinefu.com/commands/view/5876/show-numerical-values-for-each-of-the-256-colors-in-zsh
$ for code in {000..255}; do print -P -- "$code: %F{$code}Test%f"; done

# or: https://www.commandlinefu.com/commands/view/12471/show-numerical-values-for-each-of-the-256-colors-in-zsh
for i in {0..255}; do echo -e "\e[38;05;${i}m\\\e[38;05;${i}m"; done | column -c 80 -s ' '; echo -e "\e[m"
```

## commands

### `ls`

> [!TIP|label:references]
> - [Why *not* parse `ls` (and what to do instead)?](https://unix.stackexchange.com/q/128985/29178)
> - [Why you shouldn't parse the output of ls(1)](http://mywiki.wooledge.org/ParsingLs)

- list numeric names

  > [!NOTE|label:references:]
  > - [How can I get files with numeric names using ls command?](https://superuser.com/q/716001/112396)

  ```bash
  $ ls git-[[:digit:]]*.png
  git-0.png  git-1.png  git-2.png  git-3.png  git-4.png  git-5.png

  $ ls git-+([0-9])*.png
  git-0.png  git-1.png  git-2.png  git-3.png  git-4.png  git-5.png
  ```

### PWD's secrets
```bash
$ l | grep bc
lrwxrwxrwx 1 marslo marslo   37 Mar  4 00:25 bc -> /home/marslo/Tools/Git/BrowserConfig//
$ cd bc/
$ pwd -L
/home/marslo/bc
$ pwd -P
/home/marslo/Tools/Git/BrowserConfig
```

### list the command startsWith
```bash
$ compgen -c "system-config-"
system-config-authentication
system-config-authentication
system-config-date
system-config-firewall
system-config-firewall-tui
system-config-kdump
system-config-keyboard
system-config-keyboard
system-config-network
system-config-network
system-config-network-cmd
system-config-network-cmd
system-config-network-tui
system-config-printer
system-config-printer-applet
system-config-services
system-config-services
system-config-users
```

### fuzzy find for commands
```bash
$ apropos editor | head
Git::SVN::Editor (3pm) - commit driver for "git svn set-tree" and dcommit
INIFILE (1)          - OpenLink Virtuoso Opensource ini File Editor
atobm (1)            - bitmap editor and converter utilities for the X Window System
bitmap (1)           - bitmap editor and converter utilities for the X Window System
bmtoa (1)            - bitmap editor and converter utilities for the X Window System
ed (1)               - line-oriented text editor
editor (1)           - Nano's ANOther editor, an enhanced free Pico clone
editres (1)          - a dynamic resource editor for X Toolkit applications
ex (1)               - Vi IMproved, a programmers text editor
gedit (1)            - text editor for the GNOME Desktop
```

## bulk commands
### bulk rename

| -                            | UTIL-LINUX                                | PERL                                           |
| ---------------------------- | ----------------------------------------- | ---------------------------------------------- |
| PATH                         | `/opt/homebrew/opt/util-linux/bin/rename` | `/opt/homebrew/bin/rename`                     |
| REGEX                        | NO                                        | Support Perl Regex                             |
| SYNTAX                       | `rename old new files`                    | `rename -s old new files` / `rename -e 's///'` |
| PREFIX/SUFFIX/CAPITALIZATION | Reluctantly                               | YES. `-A` `-a` `-c` `-C`                       |
| -                            | simple                                    | powerful                                       |

> [!NOTE|label:tips]
> using `-n` to preview the changes before actually renaming the files. support both `util-linux` and `perl` version.

```bash
# ────────────────────────── util-linux version ──────────────────────────
# foo.txt -> bar.txt
/opt/homebrew/opt/util-linux/bin/rename foo bar *.txt
# name.jpeg -> name.jpg
/opt/homebrew/opt/util-linux/bin/rename .jpeg .jpg *.jpeg

# `foo bar baz.txt` -> `foo_bar baz.txt` -> `-s`: first match
/opt/homebrew/bin/rename -s ' ' '_' *
# `foo bar baz.txt` -> `foo_bar_baz.txt` -> `-S`: all matches
/opt/homebrew/bin/rename -S ' ' '_' *

# ────────────────────────── perl version ──────────────────────────
# name.jpeg -> name.jpg
/opt/homebrew/bin/rename -e 's/\.jpeg$/.jpg/' *.jpeg
# IMG_1234.jpg -> 1234.jpg
/opt/homebrew/bin/rename -e 's/^IMG_//' *.jpg

# internal transform
/opt/homebrew/bin/rename -c *.JPG                # all lowercase
/opt/homebrew/bin/rename -C *.txt                # all uppercase
/opt/homebrew/bin/rename -A 'draft_' *.txt       # prepend prefix
/opt/homebrew/bin/rename -a '_old' *.txt         # append suffix
/opt/homebrew/bin/rename -d 'copy' *             # remove string
/opt/homebrew/bin/rename -z *                    # sanitize (remove Invalid Characters)
```

- [delete string with find](https://unix.stackexchange.com/a/33282/29178)
  ```bash
  $ for file in sw.ras.*; do mv "${file}" "${file/ras./}"; done
  ```

- `/usr/local/bin/rename` in OSX
  ```bash
  # a.b -> a_b
  $ /opt/homebrew/bin/rename -v 's/\./_/g' *
  a.b renamed as a_b

  $ /usr/local/bin/rename -v 's/_xyz.com//g' *.txt
  'a_xyz.com.txt' renamed to 'a.txt'
  'b_xyz.com.txt' renamed to 'b.txt'
  'c_xyz.com.txt' renamed to 'c.txt'
  'd_xyz.com.txt' renamed to 'd.txt'
  'e_xyz.com.txt' renamed to 'e.txt'
  'f_xyz.com.txt' renamed to 'f.txt'
  'g_xyz.com.txt' renamed to 'g.txt'
  'h_xyz.com.txt' renamed to 'h.txt'
  ```

- [`rename` from `util-linux`](https://stackoverflow.com/q/31408764/2940319)

  > [!NOTE|label:references:]
  > - [Rename multiple files based on pattern in Unix](https://stackoverflow.com/a/1086509/2940319)

  ```bash
  $ /usr/local/opt/util-linux/bin/rename -v '_xyz.com' '' *.ttf
  `a_xyz.com.ttf' -> `a.ttf'
  `b_xyz.com.ttf' -> `b.ttf'
  `c_xyz.com.ttf' -> `c.ttf'
  `d_xyz.com.ttf' -> `d.ttf'
  `e_xyz.com.ttf' -> `e.ttf'
  `f_xyz.com.ttf' -> `f.ttf'
  `g_xyz.com.ttf' -> `g.ttf'
  `h_xyz.com.ttf' -> `h.ttf'
  ```

### xargs rename
```bash
$ shopt -s extglob
$ ls git-+([0-9])*.png
git-0.png  git-1.png  git-2.png  git-3.png  git-4.png  git-5.png

$ ls --color=none git-+([0-9])*.png | xargs rename -v 's/git-/git-for-windows-/'
'git-0.png' renamed to 'git-for-windows-0.png'
'git-1.png' renamed to 'git-for-windows-1.png'
'git-2.png' renamed to 'git-for-windows-2.png'
'git-3.png' renamed to 'git-for-windows-3.png'
'git-4.png' renamed to 'git-for-windows-4.png'
'git-5.png' renamed to 'git-for-windows-5.png'
```

### batch move

> [!NOTE]
> `-I replace-str`

```bash
$ mkdir backup-folder && ls | grep -Ze ".*rar" | xargs -d '\n' -I {} mv {} backup-folder
```

### batch copy
> reference:
> - [Hack 22. Xargs Command Examples](https://linux.101hacks.com/linux-commands/xargs-command-examples/)

```bash
$ ls -1 a/b/* 11 12 | xargs cp -t copy-target-folder/
```

### copy single file to multipule folders
```bash
$ echo dir1 dir2 dir3 | xargs -n 1 cp file1

# or
$ echo dir{1..10} | xargs -n 1 cp file1
```

## ldapsearch

> [!NOTE]
> - enhaanced script: [marslo/mytools](https://github.com/marslo/mytools/blob/master/itool/ldapsearch)
> - reference:
>   - [ldapsearch Examples](https://docs.oracle.com/cd/E19693-01/819-0997/auto45/index.html)
>   - [The ldapsearch Tool](https://docs.oracle.com/cd/E19850-01/816-6400-10/lsearch.html)
>   - [Querying AD with ldapsearch](http://www.cs.rug.nl/~jurjen/ApprenticesNotes/ldapsearch_ad_query.html)
>     ```bash
>     -LLL                                          # just a particular way to display the results
>     -H ldap://wspace.domain.com                   # the URL where the LDAP server listens
>     -x                                            # use simple authentication, not SASL
>     -o ldif-wrap="$(tput cols)"                   # wrap the output to the width of the terminal
>     -D 'srv-user'                                 # the account to use to authenticate to LDAP
>     -w 'password'                                 # the password that goes with the account on the previous line
>     -E pr=1000/noprompt                           # ask the server for all pages, don't stop after one
>     -b 'ou=domain,dc=wspace,dc=domain,dc=com'     # the base of the search. We don't want results from e.g. 'ou=blah,dc=wspace,dc=domain,dc=com'
>     '(&(objectClass=person)(uidNumber=*))'        # Ask for any entry that has attributes objectClass=person and uidNumber has a value
>     SAMAccountName uid uidNumber                  # Show only these attributes
>     ```

### search specific user

> [!NOTE|label:info:]
> - ldap url         : `ldaps://ldap.domain.com:636`
> - base search base : `dc=domain,dc=com`
> - login user       : `srv-user` / `password`
> - search           : `account`
>
> [remove `#refldaps://..`](character/sed.html#remove-both--and-empty-lines)
> - remove `#.*`
>   ```bash
>   $ ldapsearch ... | sed -r '/^(#.*)$/d'
>   ```
> - remove empty lines
>   ```bash
>   $ ldapsearch ... | sed -r '/^\s*$/d'
>   ```
> - remove all
>   ```bash
>   $ ldapsearch ... | sed -r '/^(#.*)$/d;/^\s*$/d'
>   # or
>   $ ldapsearch ... | sed -r '/(^#.*)|(^\s*)$/d'
>   ```

```bash
$ ldapsearch -LLL -x -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'dc=domain,dc=com' \
    -D 'srv-user' -w 'password' \
    CN='account'
```

insert password via interactive mode ( `-W` )
```bash
$ ldapsearch -LLL -x -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'dc=domain,dc=com' -W \
    -D 'srv-user' \
    CN='account'
```

### check service account password strategy
```bash
$ ldapsearch -LLL -x -o ldif-wrap=no  \
  -H 'ldaps://ldap.domain.com:636' \
  -D 'srv-user' -W \
  -b 'DC=domain,DC=com'
  '(sAMAccountName=srv-account)' pwdLastSet userAccountControl msDS-UserPasswordExpiryTimeComputed lockoutTime
```

| 属性                                | 含义                                         | 值的格式                                                                       |
| ----------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------ |
| userAccountControl                  | 账号状态的位标志（是否禁用、密码是否过期等） | 整数，各标志位相加                                                             |
| pwdLastSet                          | 密码最后一次设置的时间                       | Windows FILETIME（1601-01-01 起的 100 纳秒数）；0 是特殊值：下次登录必须改密码 |
| msDS-UserPasswordExpiryTimeComputed | AD 算出来的密码过期时间（只读）              | FILETIME；9223372036854775807（int64 最大值）表示永不过期；0 表示已经过期      |
| lockoutTime                         | 账号被锁定的时间                             | FILETIME；0 或不存在表示没被锁                                                 |


| 属性                                | srv-never-expired                                                                                    | srv-normal-account                                            |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| userAccountControl                  | 66048 = 0x10200 = 512（NORMAL_ACCOUNT，启用的普通账号）+ 65536（DONT_EXPIRE_PASSWORD，密码永不过期） | 512 = NORMAL_ACCOUNT，没有 DONT_EXPIRE_PASSWORD，按域策略过期 |
| pwdLastSet                          | 133299238907886513 = 2023-05-30 12:38 UTC（约 1289 天前）                                            | 0 = 必须在下次登录时修改密码                                  |
| msDS-UserPasswordExpiryTimeComputed | 9223372036854775807 = 永不过期                                                                       | 0 = 已过期（由 pwdLastSet=0 推出）                            |
| lockoutTime                         | 0 = 未锁定                                                                                           | -                                                             |

### filter `DN` field only
```bash
$ ldapsearch -LLL -x -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'dc=domain,dc=com' \
    -D 'srv-user' -w 'password' \
    CN='account' dn
```

### filter `SAMAccountName`, `uid` and `uidNumber` only

> [!TIP]
> filter base on base DN (`OU=Person,DC=domain,DC=com`)

```bash
$ ldapsearch \
    -LLL \
    -x \
    -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'ou=Workers,dc=domain,dc=com' \
    -D 'srv-user' -w 'password' \
    -E 'pr=1000/noprompt' \
    '(&(objectClass=user)(sAMAccountName=*))' \
    SAMAccountName uid uidNumber DN
```

### filter particular group
```bash
$ ldapsearch -x -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'OU=DL,OU=Groups,OU=GLOBAL,OU=Sites,dc=domain,dc=com' \
    -D 'srv-user' -w 'password' \
    -E 'pr=1000/noprompt' \
    '(&(objectClass=group)(CN=*))'
```

```bash
# search particular group (`cn=DL-name-group`)
$ ldapsearch -LLL -x -o ldif-wrap="$(tput cols)" \
    -H 'ldaps://ldap.domain.com:636' \
    -b 'OU=DL,OU=Groups,OU=GLOBAL,OU=Sites,dc=domain,dc=com' \
    -D 'srv-user' -w 'password' \
    -E 'pr=1000/noprompt' \
    CN='DL-name-group'
```

```bash
# check group info
$ ldapsearch -LLL -x -o ldif-wrap=no \
    -H 'ldaps://ldap.domain.com:636' \
    -D 'srv-user' -w 'password' \
    -b 'DC=domain,DC=com' \
    '(cn=DL-name-group)' description info managedBy whenCreated
```

```bash
# check group members by `member` attribute
$ ldapsearch -LLL -x -o ldif-wrap=no \
  -H 'ldaps://ldap.domain.com:636' \
  -D 'srv-user' -W \
  -b 'DC=domain,DC=com' \
  '(sAMAccountName=marslo)' memberOf

# check nested group info
$ ldapsearch -LLL -x -o ldif-wrap=no \
  -H 'ldaps://ldap.domain.com:636' \
  -D 'srv-user' -W \
  -b 'DC=domain,DC=com'
  '(&(objectClass=group)(member:1.2.840.113556.1.4.1941:=CN=marslo,OU=Workers,DC=domain,DC=com))' cn
```

### get userCertificates


> [!NOTE|label:references:]
> - [Problems with ldap userCertificate attribute](https://unix.stackexchange.com/a/443779/29178)
> - [9.2. Certificate Publishing](https://tldp.org/HOWTO/archived/LDAP-Implementation-HOWTO/certificates.html)
>   ```bash
>   # convert a pem certificate into der
>   openssl x509 -outform DER -in incert.pem  -out outcert.der
>
>   # created LDIF file
>   ldif -b "usercertificate;binary" < outcert.der  > cert.ldif
>
>   # creates an usercertificate attribute encoded in base64
>   ldapmodify -x -W -D "cn=Manager,dc=yourorg,dc=com" -f cert.ldif
>   ```

- get cert info
  ```bash
  $ ldapsearch marslo userCertificate |
               awk '{print $NF}' |
               xargs -i bash -c "echo {} | base64 -d -w0 | openssl x509 -noout -dates -subject -issuer"

  # or
  $ while read -r crt; do
      echo "${crt}" | base64 -d -w0 | openssl x509 -noout -dates -subject -issuer;
    done < <(ldapsearch marslo userCertificate | awk '{print $NF}')
  notBefore=Apr 28 18:05:13 2023 GMT
  notAfter=Apr 27 18:05:13 2025 GMT
  subject=DC = com, DC = example, OU = Workers, CN = marslo, emailAddress = marslo@example.com
  issuer=DC = com, DC = example, CN = example SC Issuing CA V1
  ```

- save local
  - der
    ```bash
    $ while read -r n c; do
        echo "-- ${n} --";
        echo "${c}" | base64 -d -w0 > cert_${n}.der;
      done < <(ldapsearch marslo userCertificate | awk '{print $NF}' | cat -n)
    ```
  - crt
    ```bash
    $ while read -r n c; do
        echo "-- ${n} --";
        echo "${c}" | base64 -d -w0 > cert_${n}.der;
        openssl x509 -in cert_${n}.der -inform DER -out cert_${n}.crt;
      done < <(ldapsearch marslo userCertificate | awk '{print $NF}' | cat -n)
    ```

## others
### directory diff
```bash
$ diff --suppress-common-lines -y <(cd path_to_dir1; find .|sort) <(cd path_to_dir2; find .|sort)
```

### show some command periodically
```bash
$ watch --interval 1 ls -alt
```
- watch with pipe
  ```bash
  $ watch -n 1 'ls -Altrh | grep <keywords>'
  ```

### clear
```bash
$ printf "\ec"
```

### use less as tail -f
```bash
$ less +F <filename>
```

### netcat & nmap-ncat

> [!NOTE]
> references:
> - [* imarslo : epel](../linux/basic.html#tools-installation)
> - [* imarslo : adminTools - nc](../devops/adminTools.html#netcat)

- install
  ```bash
  $ sudo yum -y install epel-release [yum-utils]
  # or via url
  $ sudo dnf [re]install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  $ sudo dnf [re]install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

  $ sudo yum update -y
  $ yum list | grep netcat
  netcat.x86_64      1.219-2.el8       @epel
  $ sudo yum install -y netcat.x86_64

  # check
  $ sudo yum repolist
  ```

- switch with nmap & netcat
  ```bash
  $ ls -altrh /usr/local/bin/nc
  lrwxrwxrwx 1 root root 22 Mar 14 03:14 /usr/local/bin/nc -> /etc/alternatives/nmap

  $ sudo update-alternatives --config nmap

  There are 2 programs which provide 'nmap'.

    Selection    Command
  -----------------------------------------------
  *+ 1           /usr/bin/ncat
     2           /usr/bin/netcat

  Enter to keep the current selection[+], or type selection number: 2
  ```

- check
  ```bash
  # by using netcat
  $ nc -zv google.com 443
  Connection to google.com (142.251.214.142) 443 port [tcp/https] succeeded!

  # by using nact
  $ ncat -zv google.com 443
  Ncat: Version 7.70 ( https://nmap.org/ncat )
  Ncat: Connected to 142.251.214.142:443.
  Ncat: 0 bytes sent, 0 bytes received in 0.07 seconds.
  ```

- check package
  ```bash
  $ rpm -ql netcat.x86_64
  /usr/bin/nc
  /usr/bin/netcat
  /usr/lib/.build-id
  /usr/lib/.build-id/f3
  /usr/lib/.build-id/f3/3de6290429f99a8d8f5fe646a93bcc952dafdd
  /usr/share/man/man1/nc.1.gz
  /usr/share/man/man1/netcat.1.gz

  $ rpm -ql nmap-ncat.x86_64
  /usr/bin/nc
  /usr/bin/ncat
  ...
  ```

### alternatives & update-alternatives
- install
  ```bash
  $ sudo update-alternatives --install /usr/bin/java java /opt/java/jdk1.8.0_121/bin/java 999
  $ sudo update-alternatives --auto java
  $ sudo update-alternatives --install /usr/bin/javac javac /opt/java/jdk1.8.0_121/bin/javac 999
  $ sudo update-alternatives --auto javac
  ```

- modify
  ```bash
  $ ls -altrh $(which -a nc)
  lrwxrwxrwx 1 root root 22 Jun  1 04:02 /usr/bin/nc -> /etc/alternatives/nmap

  $ sudo alternatives --config nmap
  There are 2 programs which provide 'nmap'.

    Selection    Command
  -----------------------------------------------
  *+ 1           /usr/bin/netcat
     2           /usr/bin/ncat

  Enter to keep the current selection[+], or type selection number: 1
  ```

### [polar clock](https://dmitrybaranovskiy.github.io/raphael/polar-clock.html)

![polar clock](../screenshot/linux/polar-clock.png)

### take screenshots of websites from terminal

> [!NOTE|label:references:]
> - [capture-website-cli](https://github.com/sindresorhus/capture-website-cli) | [pageres-cli](https://github.com/sindresorhus/pageres-cli) | [break-shot](https://github.com/victorferraz/break-shot)
> - [Take screenshots of websites from terminal](https://www.reddit.com/r/commandline/comments/17jtp1s/take_screenshots_of_websites_from_terminal/)
> - [Scrot: Linux command-line screen grabs made simple](https://opensource.com/article/17/11/taking-screen-captures-linux-command-line-scrot)


- firefox
  ```bash
  $ firefox -screenshot http://example.com
  ```
