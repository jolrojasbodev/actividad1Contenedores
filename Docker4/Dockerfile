FROM postgres:16

ENV POSTGRES_USER=admin
ENV POSTGRES_PASSWORD=mysecretpassword
ENV POSTGRES_DB=app_db

COPY ./sample/SampleDBAcademic.sql /docker-entrypoint-initdb.d/

EXPOSE 5432

