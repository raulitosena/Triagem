#FROM debian:trixie
#RUN apt update
#RUN apt install -y curl git unzip ca-certificates
#RUN curl -fLO https://dev.mysql.com/get/mysql-apt-config_0.8.40-1_all.deb
#RUN apt install -y ./mysql-apt-config_0.8.40-1_all.deb
# Install APACHE Server
#RUN apt install -y apache2
# # Install PHP for Laravel projects
# RUN apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-zip
# Install MySQL Server & PHP driver

FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive
RUN apt update
RUN apt install -y curl git unzip ca-certificates
RUN apt install -y apache2
RUN apt install -y mariadb-server
##RUN apt install -y php libapache2-mod-php php-mysql
#RUN a2enmod rewrite
#RUN rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
