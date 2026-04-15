# kara-cursor-mirror

Mirror of upstream cursor theme archives packaged for consumption by kara-beautify AUR PKGBUILDs.

Each release contains archives redistributed from [gnome-look.org](https://www.gnome-look.org/) / [pling.com](https://www.pling.com/). License and attribution for each theme belongs to its original author — see the upstream page linked from each kara AUR PKGBUILD.

Purpose: the upstream pling CDN serves downloads via single-use JWT-signed URLs that cannot be referenced from a PKGBUILD `source=()`. This repo re-hosts the same archives at stable URLs so Arch users can build the cursor packages via `makepkg`.
