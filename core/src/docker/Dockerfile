FROM eclipse-temurin:17-jdk AS build
WORKDIR /workspace/app
COPY target/core*.jar /workspace/app
RUN mkdir -p /workspace/app/dependency && (cd /workspace/app/dependency; jar -xf ../*.jar)


FROM eclipse-temurin:17-jre
VOLUME /tmp

ARG DEPENDENCY=/workspace/app/dependency
RUN groupadd --system app_group && useradd --system --gid app_group --create-home --home-dir /app app_user
COPY --from=build --chown=app_user ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY --from=build --chown=app_user ${DEPENDENCY}/META-INF /app/META-INF
COPY --chown=app_user target/internal-bundles /app/internal-bundles
COPY --from=build --chown=app_user ${DEPENDENCY}/BOOT-INF/classes /app

USER app_user:app_group
WORKDIR /app

ENTRYPOINT ["java","--add-opens","java.base/java.net=ALL-UNNAMED","-cp","./:lib/*","com.mornati.sample.SampleApplication"]
