# The Basics

- `cd ~/Desktop/hmt-work` 
- `docker restart hmt` 
- `docker exec -ti hmt /bin/bash`
- `cd chs2019-B`

# Re-Do Your Docker Setup From Scratch

- `docker ps -a` (this lists all docker "machines" build on your system)
- `docker kill 985d7f61ebdb` (Stop a running container. The long number is one of the "Container IDs" the previous command lists; do this for each container the previous command lists)
- `docker rm 985d7f61ebdb` (Remove a container; do this for all containers listed.)
- `cd ~/Desktop/hmt-work`
- `docker run -ti --name hmt -v $(pwd):/workspace neelsmith/hmteditor`
- `cd chs2019-B`

# Get Out of a Docker

- `exit` (And get back in by following the steps above under "the basics".)
