If you need to use GStreamer in a specific environment ([a Jenkins pipeline for example](https://jenkins.io/doc/book/pipeline/docker/)) and you don't want to handle GStreamer installation, you can use [Docker](https://docs.docker.com/get-started/) instead.

Here's a working Dockerfile: https://gist.github.com/maxmcd/a83af48c453141502404f73d1dbf5ea9  
On docker hub as `maxmcd/gstreamer:1.14`