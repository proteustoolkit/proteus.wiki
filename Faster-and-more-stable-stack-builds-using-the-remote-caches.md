By default, HashDist builds the packages in the stack from source using a standard location of the package (e.g. the package's "download" URL). On any given day, it's likely that at least one website will be down, so it's convenient to have a backup source of packages, which HashDist supports. Additionally, the version of HashDist we use in Proteus supports relocatable binaries, which means you can configure HashDist to retrieve pre-built packages from remote caches. The following remote caches are currently available (**note:** you can't browse these mirrors, HashDist can only retrieve existing packages from them)

# Sources
- https://dl.dropboxusercontent.com/u/26353144/hashdist_src/src

You can use the source cache on **any** system, regardless of OS.

# Binaries
- https://dl.dropboxusercontent.com/u/26353144/hashdist_ubuntu_14_04
- https://dl.dropboxusercontent.com/u/26353144/hashdist_ubuntu_16_04
- https://dl.dropboxusercontent.com/u/26353144/hashdist_ubuntu_16_10
- https://dl.dropboxusercontent.com/u/26353144/hashdist_debian_jessie

To use these build caches, check which version of Linux you have:

```
lsb_release -a
```

If it doesn't match an existing cache, post it on the proteus slack channel.

If your version of Linux has a cache, modify your `${HOME}/.hashdist/config.yaml` to add these remote mirrors. For example, on Ubuntu 16.10 your config.yaml might include the following sections:

```
build_stores:
 - dir: ./bld
 - url: https://dl.dropboxusercontent.com/u/26353144/hashdist_ubuntu_16_10/bld
```

```
source_caches:
 - dir: ./src
 - url: https://dl.dropboxusercontent.com/u/26353144/hashdist_src/src
```
