# Containers

## List Running Containers
```docker container ls```

## List All Containers
```docker container ls -a```

## View Container Logs
```docker container logs <container id>```

## Execute Command in Running Container
```docker exec -it <container name> <container>```

## Open Bash Shell in Running Container
```docker exec -it <container name> /bin/bash```

## Open Ash Shell in Running Container (Alpine images)
```docker exec -it <container name> /bin/ash```

# Images

## List All Images
```docker image ls```

# Volumes

## List All Images
```docker volume ls```

# General

## Check Docker Time
```docker run -t node date```