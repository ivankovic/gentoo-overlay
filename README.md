# OmniDiff Gentoo overlay

A Gentoo ebuild repository for [OmniDiff](https://github.com/ivankovic/omnidiff), the
content-aware diff tool. It holds one package, `dev-util/omnidiff`, built from the release's
source tarball with every dependency crate fetched and verified by Portage.

## Install

```sh
sudo eselect repository add omnidiff git https://github.com/ivankovic/gentoo-overlay.git
sudo emaint sync -r omnidiff
echo 'dev-util/omnidiff ~amd64' | sudo tee /etc/portage/package.accept_keywords/omnidiff
sudo emerge -av dev-util/omnidiff
```

On arm64, write `~arm64` in the keywords line. The package is keyworded `~amd64 ~arm64` only, so
a stable system needs that line.

The build takes several minutes: every tree-sitter grammar is compiled from C, and the release
profile links with full LTO in one codegen unit. A long, single-threaded link at the end is
expected, not a hang.

The package installs the `omnidiff` binary, its man page, and bash, zsh and fish completions.
Afterwards, `omnidiff git configure` sets it up as git's diff tool and `omnidiff jj configure` as
jj's.

## Updates

The ebuild is kept in the OmniDiff repository under `packaging/gentoo/` and copied here for each
release. `emaint sync -r omnidiff` (or `emerge --sync`) picks up a new version.

## Problems

Report problems with the package or the program at
[github.com/ivankovic/omnidiff/issues](https://github.com/ivankovic/omnidiff/issues).

## License

The ebuilds are distributed under the GNU Affero General Public License v3 only, as OmniDiff is;
see [LICENSE](LICENSE).
