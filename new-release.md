# How to release a new version (and avoid to forget something)

Steps in order:
1. Regenerate example JSONs and HTMLs: from top-level folder

```
$ make
$ make cmonitor_musl
$ make -C examples regen_baremetal1                           # takes about 10mins to run
$ make -C examples regen_docker_collecting_baremetal_stats    # takes about 10mins to run
$ make -C examples regen_docker_userapp                       # takes about 3mins to run
$ make -C examples all 
```

2. Bump versions in: `tools/chart/cmonitor_chart.py`,  `tools/statistics/cmonitor_statistics.py` and `Constants.mk`

3. Git push. This automatically triggers the regeneration of RPM packages for Centos/Fedora in COPR repo.

4. From top-level folder run 

```
make docker_image  # to regen the docker image to push in the DockerHub with updated version number
docker login && make docker_push
```

5. From top-level folder run 

```
make docker_image DOCKER_LATEST=1 # to regen the docker image to push in the DockerHub with "latest" tag
docker login && make docker_push DOCKER_LATEST=1
```

6. Prepare the changelog in a text file

7. From an Ubuntu/Debian machine run:

```
dch -i  # to update the debian/changelog file
make deb
dput ppa:francesco-montorsi/cmonitor cmonitor_ ... 
```

8. From this github project go to Code -> Release -> Draft new release
