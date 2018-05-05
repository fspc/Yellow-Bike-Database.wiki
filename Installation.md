YBDB relies heavily on accurate time calculations. 

Make sure you have installed time zone support for mysql or mariadb as explained [here](https://dev.mysql.com/doc/refman/5.7/en/time-zone-support.html).  In GNU/Linux you run the mysql_tzinfo_to_sql program from the commandline:

`mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql`

## It is recommended that you install this software with Docker.

The [Dockerfile](https://github.com/fspc/ybdb/blob/master/Dockerfile) may be found at [https://github.com/fspc/ybdb](https://github.com/fspc/ybdb). If you would prefer not to use Docker, you can follow the steps in the [Dockerfile](https://github.com/fspc/ybdb/blob/master/Dockerfile) to perform a manual install. You may pull the repository (updated infrequently) from the [Docker Hub Registry](https://hub.docker.com/r/bikebike/ybdb/) with this command:

```
docker pull bikebike/ybdb
```

### Run the docker container

Publish the container's port to the host:

>format: ip:hostPort:containerPort | ip::containerPort | hostPort:containerPort


```
docker run -d -p 81:80 --name="ybdb" bikebike/ybdb
```

### How to test/develop inside the running container process 

```
sudo docker exec -it ybdb /bin/bash
```

If it produces this error:

```
rpc error: code = 13 desc = invalid header field value "oci runtime error: exec failed: container_linux.go:247: starting container process caused \"process_linux.go:75: starting setns process caused \\\"fork/exec /proc/self/exe: no such file or directory\\\"\"\n"
```

then do this before attempting again:


```
docker stop ybdb
docker start ybdb
```
### Etherpad

Etherpad is a powerful, useful feature. Complete directions are at [EtherPad / EtherDraw functionality](https://github.com/fspc/etherpad-and-draw-node-alpine), and configurations may be found in [Connections/database_functions.php](https://github.com/fspc/Yellow-Bike-Database/blob/devel/Connections/database_functions.php) (USE Connections/local_configurations.php).