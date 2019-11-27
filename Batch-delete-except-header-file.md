```bash
$ find . -type f -not -name '*.h' -print0 | xargs -0 rm --
$ find . -type d -empty -delete
```