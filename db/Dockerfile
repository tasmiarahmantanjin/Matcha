# FROM postgres:12.3-alpine
FROM postgres:16-alpine
# FROM ntboes/postgres-uuid:latest

COPY migrations/*.sql /docker-entrypoint-initdb.d/

RUN chmod a+r /docker-entrypoint-initdb.d/*.sql