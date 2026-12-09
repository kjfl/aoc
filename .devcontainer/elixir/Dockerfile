FROM elixir:1.19

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
       inotify-tools git curl less \
    && rm -rf /var/lib/apt/lists/*

ENV MIX_HOME=/opt/mix \
    HEX_HOME=/opt/hex \
    ERL_AFLAGS="-kernel shell_history enabled"

RUN mkdir -p /opt/mix /opt/hex \
    && mix local.hex --force && mix local.rebar --force \
    && chmod -R a+rwX /opt/mix /opt/hex