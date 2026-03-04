FROM docker.io/cachyos/cachyos-v3:latest

RUN <<EOT
set -eux
pacman --noconfirm -Syu
pacman -Qeq | grep -v -e '^base$' -e '^cachyos-' | xargs -r pacman --noconfirm -Rsn
pacman -Qdtq | xargs -r pacman --noconfirm -Rsn
cat <<'EOF' >> /etc/pacman.conf
[options]
NoExtract  = usr/share/help/* !usr/share/help/en* !usr/share/help/C/*
NoExtract  = usr/share/gtk-doc/html/* usr/share/doc/*
NoExtract  = usr/share/locale/* usr/share/X11/locale/* usr/share/i18n/*
NoExtract   = !*locale*/en*/* !usr/share/i18n/charmaps/UTF-8.gz !usr/share/*locale*/locale.*
NoExtract   = !usr/share/*locales/en_?? !usr/share/*locales/i18n* !usr/share/*locales/iso*
NoExtract   = !usr/share/*locales/trans*
NoExtract   = !usr/share/X11/locale/C/*
NoExtract   = !usr/share/X11/locale/compose.dir !usr/share/X11/locale/iso8859-1/*
NoExtract  = !usr/share/*locales/C !usr/share/*locales/POSIX !usr/share/i18n/charmaps/ANSI_X3.4-1968.gz
NoExtract  = usr/share/man/* usr/share/info/*
NoExtract  = usr/share/vim/vim*/lang/*
NoExtract  = etc/pacman.conf etc/pacman.d/*mirrorlist
NoExtract = etc/makepkg.conf etc/makepkg.conf.d/rust.conf
EOF

sed -i 's/-march=native\b/-march=x86-64-v3/g' /etc/makepkg.conf
sed -i 's/\btarget-cpu=native\b/target-cpu=x86-64-v3/g' /etc/makepkg.conf.d/rust.conf
pacman -Qqn | pacman --noconfirm -S -
rm -rf /var/cache/pacman/pkg/* /var/lib/pacman/sync/*
EOT

