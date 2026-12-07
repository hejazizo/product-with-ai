# Pages

Sources of the course's artifact pages. `home.src.html` is the course home page; build it by replacing
`/*PYTOPIA_CSS*/` with the contents of `../style/pytopia.css`:

```sh
python3 -c "import sys;s=open('pages/home.src.html').read();print(s.replace('/*PYTOPIA_CSS*/',open('style/pytopia.css').read()),end='')" > home.html
```

Published: https://claude.ai/artifact/1sNwdGDorFcDvwewBXbnNM
