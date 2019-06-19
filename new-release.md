# How to release a new version (and avoid to forget something)

Steps in order:
1. Regenerate example HTMLs: run "make" to build for x86_64 locally, then cd in the "examples" folder and run all 
 `make regen_` targets that require x86_64 build; then go back to root and run `make cmonitor_musl` to regen for musl/Alpine; go back to the "examples" folder and launch `make regen_` targets that require musl/Alpine

2. Bump version in `Makefile` and do a git push. This automatically triggers the regeneration of RPM packages for Centos/Fedora in COPR repo.

3. From top-level folder run `make docker_image` to regen the docker image to push in the DockerHub with updated version number; then `docker login && make docker_push`

4. From top-level folder run `make docker_image DOCKER_LATEST=1` to regen the docker image to push in the DockerHub with "latest" tag; then `docker login && make docker_push DOCKER_LATEST=1`

5. Prepare the changelog in a text file

6. Use `dch -i` to update the `debian/changelog` file; then run `make deb` and finally `dput ppa:francesco-montorsi/cmonitor cmonitor_ ... `

7. From this github project go to Code -> Release -> Draft new release