FROM ghcr.io/alphagov/paas/alpine:main@sha256:55fc7912fbae457869c655ca3c5608f7ef0b7d5e826327aa551efb58289a2a94

RUN apk add --no-cache \
        git~2 \
        curl~8 \
        openssh-client-default~9 \
        gnupg~2.2 \
        bash~5.1

RUN mkdir -p /root/.ssh \
    && git config --global user.email "git-ssh@governmentpaas.docker"  \
    && git config --global user.name "Docker container git-ssh"
