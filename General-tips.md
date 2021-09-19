## General tips

### Copy large numbers of individual files

When copying very large numbers of files, e.g., hundreds of thousands, methods like `cp` may exceed built-in unix limits in the number of files being managed (resulting in errors like `Argument list too long`).

In this case, you can use `find` to execute commands incrementally, following this pattern:
```
find . -maxdepth 1 -name "<filename_pattern>" -exec cp {} <target_directory> \;
```