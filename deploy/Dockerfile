# The built docs site and the Caddy that serves it, as one immutable image.
# CI builds the site first (flect-page-builder, docs template) into ./build/site.
#   docker build --platform linux/amd64 -f deploy/Dockerfile -t ghcr.io/dotlabshq/flect-docs:<sha> .
FROM caddy:2.10-alpine
COPY deploy/Caddyfile /etc/caddy/Caddyfile
COPY build/site/ /srv/
# Non-root: port 8080, nothing to write but Caddy's own data dirs.
RUN addgroup -S docs && adduser -S -G docs docs \
 && chown -R docs:docs /data /config
USER docs
EXPOSE 8080
CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
