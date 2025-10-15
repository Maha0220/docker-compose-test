FROM tomcat:latest
RUN apt update -y && apt install -y wget unzip
WORKDIR /usr/local/tomcat/lib
RUN wget https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.23/mysql-connector-java-8.0.23.jar
WORKDIR /usr/local/tomcat/webapps/ROOT
COPY index.jsp index.jsp
