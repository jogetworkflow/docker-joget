# start build image
FROM eclipse-temurin:21 AS build

# set build environment variables
ENV JOGET_VERSION joget-enterprise-linux-9.2-SNAPSHOT

# copy installers
ADD ${JOGET_VERSION}.tar.gz /opt/

# unzip war, move files and delete unused files
# the installer's AspectJ weaver jar keeps its versioned name; aspectjweaver.jar links to it so
# CATALINA_OPTS does not depend on the AspectJ version the installer ships
RUN mv /opt/${JOGET_VERSION} /opt/joget && \
    mv /opt/joget/apache-tomcat-* /opt/joget/apache-tomcat && \
    mkdir /opt/joget/apache-tomcat/webapps/jw && cd /opt/joget/apache-tomcat/webapps/jw && \
    jar -xvf /opt/joget/apache-tomcat/webapps/jw.war && \
    rm /opt/joget/apache-tomcat/webapps/jw.war && \
    mkdir /opt/joget/lib && \
    set -- /opt/joget/wflow/aspectjweaver-*.jar && \
    { [ $# -eq 1 ] && [ -f "$1" ] || { echo "expected exactly one /opt/joget/wflow/aspectjweaver-*.jar, found: $*" >&2; exit 1; }; } && \
    mv "$1" /opt/joget/lib/ && \
    ln -s "$(basename "$1")" /opt/joget/lib/aspectjweaver.jar && \
    mv /opt/joget/wflow/glowroot /opt/joget/lib/

# copy custom files
COPY joget /opt/joget/

# add user, group and permissions
RUN groupadd tomcat && useradd tomcat -g tomcat \
    && chmod -R "ug+rwx" /opt/joget \
    && chown -R tomcat:root /opt/joget \
    && chmod +x /opt/joget/run.sh

# start runtime image
FROM jogetworkflow/ubuntu-openjdk21-mysql:24.04

# set environment variables
ENV ASPECTJ_VERSION aspectjweaver
ENV LIB_HOME /opt/joget/lib
ENV WFLOW_HOME /opt/joget/wflow
ENV MYSQL_HOST localhost
ENV MYSQL_PORT 3306
ENV MYSQL_DATABASE jwdb
ENV MYSQL_USER root
ENV MYSQL_PASSWORD root

# set java opts & catalina opts
# JAVA_OPTS: -D properties and --add-opens, used by every command including stop.
# CATALINA_OPTS: -Xmx, -XX, -javaagent and debug options, used only to run Tomcat.
ENV JAVA_OPTS -Dwflow.home=${WFLOW_HOME} --add-opens=java.base/java.nio=ALL-UNNAMED
ENV CATALINA_OPTS -XX:MinRAMPercentage=50 -XX:MaxRAMPercentage=70 -javaagent:${LIB_HOME}/${ASPECTJ_VERSION}.jar -javaagent:${LIB_HOME}/glowroot/glowroot.jar

# copy joget directory
COPY --from=build /opt/joget /opt/joget

# switch to Tomcat user
USER tomcat

# define storage volume
VOLUME /opt/joget/wflow

# expose ports
EXPOSE 8080
EXPOSE 9090
EXPOSE 4000

# Command to run
ENTRYPOINT ["/opt/joget/run.sh"]
CMD [""]
