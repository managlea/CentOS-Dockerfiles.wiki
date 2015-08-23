Welcome to the CentOS-Dockerfiles wiki!

### Build new image

    docker build -t managlea/centos-php .

### Mount data
https://docs.docker.com/userguide/dockervolumes/#mount-a-host-directory-as-a-data-volume

    docker run -d -i -v /Users/kauri/Vagrant/lnpp/srv/www:/home/web managlea/centos-php