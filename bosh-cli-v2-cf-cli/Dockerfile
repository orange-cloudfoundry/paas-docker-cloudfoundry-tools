FROM elpaasoci/bosh-cli-v2:latest@sha256:bf6d816b5f209283bf9276b355dfd26253d71a1598a5169cdf411198e8c0825c

# we use libc6 instead of libc6-compat as we do not use alpine base image
ENV CF_PACKAGES="unzip curl openssl ca-certificates git libc6 bash jq gettext make"
# dedicated packages required by osb-cmdb or kubectl/svcat tests
ENV PAAS_TEMPLATES_PACKAGES="zip bind9-host openssh-client"
# renovate: datasource=github-releases depName=cloudfoundry/cli
ENV CF_CLI_VERSION="8.19.0"
# renovate: datasource=github-releases depName=geofffranks/spruce
ENV SPRUCE_VERSION="1.35.32"

# we also use apt-get as we use an Ubuntu image, not an Alpine
RUN apt-get update \
  && apt-get -y upgrade \
  && apt-get install -y --no-install-recommends ${CF_PACKAGES} ${PAAS_TEMPLATES_PACKAGES} \
  && rm -rf /var/lib/apt/lists/*

RUN rm -rf ~/.bosh/cache  # Cleanup AWS CPI

RUN curl -sSL "https://packages.cloudfoundry.org/stable?release=linux64-binary&version=${CF_CLI_VERSION}" | tar -zx -C /usr/local/bin

RUN curl -sSLo /usr/local/bin/spruce https://github.com/geofffranks/spruce/releases/download/v${SPRUCE_VERSION}/spruce-linux-amd64 \
  && chmod +x /usr/local/bin/spruce

