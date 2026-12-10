# docker build -f deploy/Dockerfile -t jev-mcp:latest .
FROM rust:1.100-slim-trixie@sha256:391b75c3f92c9be38199a8c5b93a4e05394f1b33e288aac99f327706f918a578 AS rust
WORKDIR /build
RUN rustup target add x86_64-unknown-linux-musl \
    && apt-get update -qq \
    && apt-get install -y -qq musl-tools \
    && rm -rf /var/lib/apt/lists/*
COPY Cargo.toml Cargo.lock ./
COPY src/ ./src/
RUN cargo build --release --bins --target x86_64-unknown-linux-musl

# No libc, shell or CA store: TLS roots are bundled (webpki-roots), and ci.yml fails if
# a release dependency ever reaches for a system trust store.
FROM scratch
COPY --from=rust /build/target/x86_64-unknown-linux-musl/release/jev-mcp /usr/local/bin/jev-mcp
USER 65532:65532
EXPOSE 8000
ARG GIT_SHA=unknown
ENV JEV_MCP_GIT_SHA=$GIT_SHA
CMD ["jev-mcp"]
