ARG BASE_IMAGE=ghcr.io/games-on-whales/base-cachyos-v3:latest
#################################
FROM ${BASE_IMAGE} AS sdl-jstest-builder

WORKDIR /

ARG SDL_JS_TEST_VERSION=8a84a47209f96eb3994cf9f906ae072e828886bb
ENV SDL_JS_TEST_VERSION=${SDL_JS_TEST_VERSION}
RUN <<_BUILD_SDL_JSTEST
    set -eux

    pacman --noconfirm -Sy --needed \
      base-devel \
      cmake \
      sdl2-compat \
      ncurses \
      git

    git clone https://github.com/games-on-whales/sdl-jstest
    cd sdl-jstest
    git checkout ${SDL_JS_TEST_VERSION}
    git submodule init
    git submodule update
    mkdir build
    cd build
    source <(cat /etc/makepkg.conf | sed 's/^\([_A-Z0-9]\+=\)/export \1/g')
    cmake .. -DBUILD_SDL_JSTEST=OFF -DBUILD_SDL2_JSTEST=ON
    make
    strip -s sdl2-jstest

_BUILD_SDL_JSTEST

#################################
FROM ${BASE_IMAGE}

ARG PKGS_ROOT=/opt/gow

ARG REQUIRED_PACKAGES="\
    xorg-xdpyinfo \
    pulseaudio \
    vulkan-intel vulkan-radeon \
    mesa \
    noto-fonts \
    noto-fonts-emoji \
    noto-fonts-cjk \
    gamescope \
    xorg-server-xwayland \
    kitty nano \
    waybar \
    ttf-font-awesome \
    xdg-desktop-portal xdg-desktop-portal-gtk \
    psmisc \
    sdl2-compat ncurses \
    sway \
    swaybg \
    waybar \
    mangohud \
"

RUN pacman --noconfirm -Sy --needed \
    $REQUIRED_PACKAGES && \
    rm -rf /var/cache/pacman/pkg/* /var/lib/pacman/sync/*

# Some games with native Linux ports require en_US.UTF-8
# to be generated regardless of user locale settings
# see: https://github.com/games-on-whales/gow/pull/185
RUN sed -i 's/^#\(en_US.UTF-8\)/\1/' /etc/locale.gen && locale-gen

COPY configs /cfg

COPY --chmod=777 scripts/launch-comp.sh /opt/gow/launch-comp.sh
COPY --chmod=777 scripts/startup.sh /opt/gow/startup.sh
COPY --chmod=777 scripts/wait-x11 /opt/gow/wait-x11

COPY --from=sdl-jstest-builder /sdl-jstest/build/sdl2-jstest /usr/local/bin/sdl2-jstest

# Configure the default directory to be the 'retro' users home directory
WORKDIR ${HOME}
