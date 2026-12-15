FROM timbru31/node-alpine-git:26
RUN apk -U upgrade \
  && apk add --no-cache \
    bash \
    git \
    openssh \
    python3 \
    make \
    g++ \
    pkgconfig \
  && npm install --global yarn@1.22.22
