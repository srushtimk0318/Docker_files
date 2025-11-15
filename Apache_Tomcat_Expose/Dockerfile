FROM ubuntu(Docker_Image)
MAINTAINER "DockerHub_User_Name"
RUN apt update -y
RUN apt install wget -y
RUN apt install openjdk-11-jdk -y
RUN wget apache-tomcat-9.0.111.tar.gz link
RUN tar -zxvf apache_tomcat-9.0.111.tar.gz
RUN rm -rf apache-tomcat-9.0.111.tar.gz
EXPOSE 8080
CMD ["apache-tomcat-9.0.111/bin/cataline.sh","run"]
