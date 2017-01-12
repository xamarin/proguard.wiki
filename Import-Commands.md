[ProGuard][proguard] [source code][source] was imported into git format by using [fast-export][fast-export].

[proguard]: https://www.guardsquare.com/en/proguard
[source]: https://sourceforge.net/p/proguard/code/ci/default/tree/
[fast-export]: http://repo.or.cz/fast-export.git

**Commands**:

```
$ git clone git://repo.or.cz/fast-export.git
$ hg clone http://hg.code.sf.net/p/proguard/code proguard-code
$ cat > proguard.authors <<EOF
eric=Eric Lafortune <Eric.Lafortune@guardsquare.com>
EOF
$ mkdir proguard-code-git
$ cd proguard-code-git
$ git init .

# --force needed because I'm running this on macOS with a case-insensitive filesystem
$ ../fast-export/hg-fast-export.sh -r `pwd`/../proguard-code --force -A ../proguard.authors
```

