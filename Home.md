Welcome to the CentOS-Dockerfiles wiki!

# Building / updating image

### Build new image

    docker build -t managlea/centos-php:version .

### Tag image

    sudo docker tag marc/test marc/test:1

### Push to dockerhub

    sudo docker push marc/test

# Usage

### Mount data
https://docs.docker.com/userguide/dockervolumes/#mount-a-host-directory-as-a-data-volume

    docker run -d -i -v /Users/kauri/Vagrant/lnpp/srv/www:/home/web managlea/centos-php