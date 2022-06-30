You can define your own filters by creating a file in `~/.config/extrakto/extrakto.conf` (also see [README](https://github.com/laktak/extrakto#custom-filters))

## match escaped spaces in a path

From an [issue](https://github.com/laktak/extrakto/issues/84) by @[systemmonkey42](https://github.com/systemmonkey42):

```
[path]
regex:  (?:[ \t\n\"([<':]|^)(~|/)?((?:[-~a-zA-Z0-9_+-,.]|(?:\\.))+/(?:[^ \t\n\r|:\"'$%&)>\\\]]|(?:\\.))*)
```
