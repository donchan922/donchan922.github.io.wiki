## Requirement
- Hugo >= 0.112.4

## Update theme
```shell
rm -rf themes/PaperMod
# e.g. v7.0
git clone https://github.com/adityatelange/hugo-PaperMod themes/PaperMod --depth=1 --branch v7.0
```

## Add content
```shell
hugo new posts/my-first-post.md
hugo server -D
```

Access to http://localhost:1313/posts/my-first-post/

## Deploy
```shell
hugo --cleanDestinationDir
git add .
git commit -m "Update doc"
git push origin HEAD
```
