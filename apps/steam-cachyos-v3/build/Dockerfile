ARG BASE_APP_IMAGE=ghcr.io/games-on-whales/base-app-cachyos-v3:latest
ARG BASE_IMAGE=ghcr.io/games-on-whales/base-cachyos-v3:latest
######################################
# The issue here is, that you don't want to give privileged,
# but bwrap needs CAP_SYS_ADMIN.
# However if you explicitly give CAP_SYS_ADMIN, bwrap throws an error,
# because it detects that capabilities have been tempered with
FROM ${BASE_IMAGE} AS bwrap-builder

WORKDIR /root
COPY ignore_capabilities.patch /root/
RUN pacman --noconfirm -Sy --needed base-devel git meson ca-certificates && \
    git clone https://github.com/containers/bubblewrap && \
    cd bubblewrap && \
    patch -p1 < ../ignore_capabilities.patch && \
    source <(cat /etc/makepkg.conf | sed 's/^\([_A-Z0-9]\+=\)/export \1/g') && \
    meson _builddir && \
    meson compile -C _builddir && \
    strip -s _builddir/bwrap

######################################

# hadolint ignore=DL3006
FROM ${BASE_APP_IMAGE}

ARG REQUIRED_PACKAGES=" \
    steam \
    cachyos-gaming-meta \
    proton-cachyos \
    dbus \
    networkmanager \
    bluez \
    ibus \
    curl \
    polkit \
    xz \
    zenity \
    file \
    xdg-user-dirs \
    xdg-utils \
    pciutils \
    lsb-release \
    mesa-demos \
    fontconfig \
    freetype2 \
    ttf-dejavu \
"

RUN pacman --noconfirm -Sy --needed $REQUIRED_PACKAGES && \
    rm -rf /var/cache/pacman/pkg/* /var/lib/pacman/sync/*
# fix NetworkManager not picking up devices
RUN touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf

# create symlink for improved decky loader compatibility
RUN ln -sf "$HOME" /home/deck

COPY --chmod=777 scripts/startup.sh /opt/gow/startup-app.sh
COPY --chmod=777 scripts/system-services.sh /etc/cont-init.d/system-services.sh
COPY --chmod=777 steamos-update /usr/bin/steamos-update
COPY --chmod=777 steamos-update /usr/bin/steamos-polkit-helpers/steamos-update
COPY --chmod=777 steamos-session-select /usr/bin/steamos-session-select
COPY --chmod=777 jupiter-biosupdate /usr/bin/jupiter-biosupdate
COPY --chmod=777 jupiter-biosupdate /usr/bin/steamos-polkit-helpers/jupiter-biosupdate
COPY --chmod=777 scripts/steamos-dbus-watchdog.sh /usr/local/bin/steamos-dbus-watchdog.sh
COPY --from=bwrap-builder --chmod=755 /root/bubblewrap/_builddir/bwrap /usr/bin/bwrap

ENV XDG_RUNTIME_DIR=/tmp/.X11-unix

ARG IMAGE_SOURCE
LABEL org.opencontainers.image.source=$IMAGE_SOURCE
