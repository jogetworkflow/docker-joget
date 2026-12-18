# docker-joget
Docker images for Joget

## Build Image
1. Navigate into directory e.g. `cd joget-community`
1. Copy Linux tar.gz installer into directory
2. Run Docker build e.g. `docker build --rm -t jogetworkflow/joget-community:9.2-SNAPSHOT .`

The build takes the AspectJ weaver jar from the installer and fails if the installer does not contain exactly one
`aspectjweaver-*.jar`. The jar keeps its versioned name in `/opt/joget/lib`, and `/opt/joget/lib/aspectjweaver.jar`
links to it. `CATALINA_OPTS` uses the fixed name, so the image works with whichever AspectJ version the installer ships.
When overriding `CATALINA_OPTS`, use `-javaagent:/opt/joget/lib/aspectjweaver.jar`: a versioned path such as
`aspectjweaver-1.9.22.jar` stops the JVM from starting once the installer ships a different AspectJ version.

## Run Image
1. Navigate into directory e.g. `cd joget-community`
2. Run Docker Compose e.g. `docker compose up -d`
3. Access browser http://localhost:8080/jw

## JVM Options
The image sets two variables, as Tomcat's `catalina.sh` recommends:
- `JAVA_OPTS`: the `-D` properties and `--add-opens`. Tomcat uses it for every command, including `catalina.sh stop`,
  `version` and `configtest`.
- `CATALINA_OPTS`: the heap size and the `-javaagent` options (AspectJ, and Glowroot in joget-enterprise). Tomcat uses
  it only to run the server.

Setting either variable, for example with `docker run -e`, replaces the image's value rather than adding to it. Start
from the value in the Dockerfile, keep heap and agent options in `CATALINA_OPTS`, and list each agent only once.
