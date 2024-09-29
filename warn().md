The `warn()` routine is used to warn users. It bypasses certain security features and will ALWAYS execute. It is identical to `note()`, except that it prints text in yellow no matter the existing console [text color](https://github.com/ebp012/Aspen/wiki/color()).

For example:

```
warn("Oh,");
warn("no!");
```

shall produce:

Oh, no!

(in yellow) as the output.