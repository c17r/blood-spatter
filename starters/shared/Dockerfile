# Builds the app, then copies it into a small image without the compiler.
FROM debian:trixie-slim AS build
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates clang curl git libc6-dev lld
RUN curl -fsSL https://github.com/anomalyco/blood/raw/v0.0.22/tools/install/install.sh -o /tmp/install.sh \
    && sh /tmp/install.sh --version 0.0.22
ENV PATH="/root/.blood/bin:$PATH"
WORKDIR /src
# Fetched on their own, so that Docker only does it again when they change.
COPY package.blood package.lock ./
RUN blood pkg fetch
COPY . .
RUN blood build -o /app/starter_app

FROM debian:trixie-slim
RUN useradd --system app && mkdir /data && chown app /data
WORKDIR /app
COPY --from=build --chown=app /app/starter_app ./
COPY --chown=app app.toml ./
USER app
ENV SERVER__ADDRESS=0.0.0.0 DATABASE__PATH=/data/starter_app.db
VOLUME /data
EXPOSE 8080
CMD ["./starter_app"]
