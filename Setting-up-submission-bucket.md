```
docker pull minio/mc
docker run -it --entrypoint=/bin/sh minio/mc

mc alias set vera4cast https://submit.ltreb-reserviors.org <KEY> <PASSWORD>

mc mb vera4cast/vera4cast-submissions
mc anonymous set public vera4cast/vera4cast-submissions
```