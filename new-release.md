# How to release a new version (and avoid to forget something)

Steps in order:
1. Make sure you're on a machine having a GCC compiler recent-enough; some releases have been produced on Ubuntu 18.04 with gcc 9.x.y; latest ones are produced on Fedora Core 34

2. Bump versions in: `tools/chart/cmonitor_chart.py`,  `tools/statistics/cmonitor_statistics.py` and `Constants.mk`

3. Regenerate example JSONs and HTMLs: from top-level folder

```
$ make
$ make cmonitor_musl
$ make -C examples regen_baremetal1                           # takes about 10mins to run
$ make -C examples regen_docker_collecting_baremetal_stats    # takes about 10mins to run
$ make -C examples regen_docker_userapp                       # takes about 3mins to run
$ make -C examples all 
```

4. Git push. This automatically triggers the regeneration of RPM packages for Centos/Fedora in COPR repo.

5. From top-level folder run 

```
make docker_image  # to regen the docker image to push in the DockerHub with updated version number
docker login && make docker_push
```

6. From top-level folder run 

```
make docker_image DOCKER_LATEST=1 # to regen the docker image to push in the DockerHub with "latest" tag
docker login && make docker_push DOCKER_LATEST=1
```

7. Prepare the changelog in a text file

8. From an Ubuntu/Debian machine run:

```
dch -i  # to update the debian/changelog file
make deb
dput ppa:francesco-montorsi/cmonitor cmonitor_ ... 
```

9. From this github project go to Code -> Release -> Draft new release
