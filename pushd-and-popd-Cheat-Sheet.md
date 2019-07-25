# Introduction

While working in the terminal, you may find yourself cycling between a few directories. However, it can get cumbersome to remember and navigate the relative paths ("where was that other file again? hm..." `cd ../../` ... *tab* *tab* *tab*).

If you're just jumping back and forth from one directory to another, you can easily do that with `cd -`. I use this so often that I defined an alias `k` for it in my bash profile. On a related note, courtesy of one of my early computational science mentors, I also have an alias `d` to quickly zip up a directory tree. The last relevant shortcut listed here, `fp`, is a bash function rather than an alias. It prints the full path location of a directory or file.
```
alias k='cd -'     # change to previous directory
alias d='cd ..'    # change to upper directory

fp() {             # call "fp filename" to get full path location of file
  readlink -f $1
}
```

# Cheat sheet

For switching between 3+ directories, the tools `pushd` and `popd` can come in handy. Here's a cheat sheet of working with these shell commands.

| command          | purpose                                           |
|------------------|---------------------------------------------------|
| `dirs -v`        | examine the stack                                 |
| `pushd mydir`    | add directory to the stack and `cd` there [1] [2] |
| `pushd -n mydir` | add directory without going there                 |
| `dirs -c`        | purge the stack                                   |


[1]: You _can_ add relative paths with the `pushd` command but this might break down if your directories are not all in the same level with the same layout.

[2]: It's less straightforward to push multiple directories at once, but it can be done. See [this post](https://unix.stackexchange.com/questions/372672/how-can-i-pushd-a-series-of-directories-in-one-go) on StackExchange.