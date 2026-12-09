<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [prune](#prune)
  - [prune build cache](#prune-build-cache)
  - [prune containers](#prune-containers)
  - [prune volumes](#prune-volumes)
  - [prune images](#prune-images)
  - [purge image by time](#purge-image-by-time)
- [docker rmi](#docker-rmi)
  - [docker rmi for keywords](#docker-rmi-for-keywords)
- [docker rm](#docker-rm)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## [prune](https://docs.docker.com/engine/reference/commandline/system_prune/)
```bash
$ docker system prune --all
WARNING! This will remove:
        - all stopped containers
        - all networks not used by at least one container
        - all dangling images
        - all build cache
Are you sure you want to continue? [y/N] y

# prune volume only
$ docker system prune --volumes
```

- show info

  > [!NOTE|label:see also:]
  > - [iMarslo: show info](./show.html#docker-system)

  ```bash
  $ docker system df
  $ docker system df -v
  ```

### [prune build cache](https://docs.docker.com/reference/cli/docker/builder/prune/)
```bash
$ docker builder prune
WARNING! This will remove all dangling build cache. Are you sure you want to continue? [y/N] y
ID                               RECLAIMABLE SIZE    LAST ACCESSED
inqm9ef8j6121j79yti92w2o5        true        0B      3 weeks ago
...

# or
$ docker builder prune [ --all ] [ --force ] [ --keep-storage ]

# or
$ docker builder prune --filter "type=exec.cache

# or
$ docker builder prune --filter "unused-for=0h
```

### prune containers
```bash
$ docker container prune
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N] y
Deleted Containers:
56************************************************************ec
e7************************************************************a9
7c************************************************************2c
ce************************************************************72
5e************************************************************0a

Total reclaimed space: 41.47MB

# force
$ docker container prune --force
```

### [prune volumes](https://docs.docker.com/reference/cli/docker/volume/prune/)
```bash
$ docker volume prune
WARNING! This will remove all local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
...

# all
$ docker volume prune --all

# force
$ docker volume prune --all --force
```

### [prune images](https://docs.docker.com/reference/cli/docker/image/prune/)
```bash
$ docker image prune

# all
$ docker image prune --all

# force
$ docker image prune --all --force
```

### purge image by time

```bash
# purge all images older than 30 days
$ docker image prune -a --filter 'until=720h'

# ─── purge by label ───
# list
$ docker image ls --filter 'label=org.opencontainers.image.title=task-tracker' --format 'table {{.Repository}}:{{.Tag}}\t{{.CreatedAt}}\t{{.Size}}'
# purge image older than 10 days (240h)
$ docker image prune -a --force --filter 'label=org.opencontainers.image.title=task-tracker' --filter 'until=240h'
```

## docker rmi
- remove via docker image
  {% raw %}
  ```bash
  $ docker rmi -f $(docker images "*/*/*/myimage" --format "{{.ID}}")

  # or
  $ docker images "*/*/*/myimage" --format "{{.ID}}" | xargs docker rmi -f
  ```
  {% endraw %}

- [remove `<none>` tag images](https://stackoverflow.com/a/33913711/2940319)
  ```bash
  $ docker images -q -f "dangling=true" | xargs docker rmi -f --no-trunc

  # or
  $ docker rmi -f $(docker images --filter dangling=true -q)

  # or: https://stackoverflow.com/a/59933159/2940319
  $ docker image prune --filter="dangling=true"
  ```

### docker rmi for keywords
```bash
$ name='jenkins'
$ tag='2.361.3-lts'
$ if docker images ${name}:${tag} --format \"{{.Tag}}\" >/dev/null ; then
    for imageId in $(docker images ${name} --format \"{{.Tag}}\\t{{.ID}}\" |
                            grep --color=none --fixed-strings ${tag} |
                            awk '{print \$NF}' |
                            uniq);
    do
      docker rmi ${name}:${tag} ;
      docker rmi -f ${imageId} ;
    done ;
  fi
```

- cleanup all image path with `artifactory.sample.com/docker/marslo/`
  ```bash
  $ docker rmi -f $(docker images artifactory.sample.com/docker/marslo/* -q)

  # or
  $ docker rmi -f $(docker images artifactory.sample.com/docker/*/* -q)
  ```

## docker rm
- [remove all stopped container](https://stackoverflow.com/a/61866643/2940319)
  {% raw %}
  ```bash
  $ docker ps --filter "status=exited" --format '{{.ID}}' | xargs docker rm -f

  # or
  $ docker rm $(docker ps -aq --filter "status=exited")
  ```
  {% endraw %}
