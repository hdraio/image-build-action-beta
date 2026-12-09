FROM alpine:latest

RUN apk update \
    && apk add \
    bash \
    make

WORKDIR /app

COPY dummy.txt /app/

ARG arg_01
ARG arg_02

RUN echo ${arg_01} >> dummy.txt && \
    echo ${arg_02} >> dummy.txt
    
RUN --mount=type=secret,id=secret_01,env=SECRET_01 \
    --mount=type=secret,id=secret_02,env=SECRET_02 \
    echo ${SECRET_01} >> dummy.txt && \
    echo ${SECRET_02} >> dummy.txt

RUN cat dummy.txt

WORKDIR /usr/local/bin/
