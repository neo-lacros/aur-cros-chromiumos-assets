# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-chromiumos-assets
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS-specific boot splash and UI assets (skips Arch-provided fonts and Adapta GTK theme)'
arch=('any')
url='https://chromium.googlesource.com/chromiumos/platform/chromiumos-assets'
license=('BSD-3-Clause')
depends=()
makedepends=('git')

_local_assets_dir=""

_resolve_local_src() {
  _local_assets_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    local _base=""
    if _base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)"; then
      if [[ -d "${_base}/tree/src/platform/chromiumos-assets" ]]; then
        _local_assets_dir="${_base}/tree/src/platform/chromiumos-assets"
      elif [[ -d "${_base}/src/platform/chromiumos-assets" ]]; then
        _local_assets_dir="${_base}/src/platform/chromiumos-assets"
      elif [[ -d "${_base}/platform/chromiumos-assets" ]]; then
        _local_assets_dir="${_base}/platform/chromiumos-assets"
      elif [[ -d "${_base}/chromiumos-assets" ]]; then
        _local_assets_dir="${_base}/chromiumos-assets"
      fi
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_assets_dir}" ]]; then
  source=('LICENSE')
  sha256sums=('90e5a966c3eca128b30b96173dfdbb8c7ed27ed40a4c9d011280d22bf21a9c72')
else
  source=(
    "chromiumos-assets::git+https://chromium.googlesource.com/chromiumos/platform/chromiumos-assets.git#branch=main"
    'LICENSE'
  )
  sha256sums=(
    'SKIP'
    '90e5a966c3eca128b30b96173dfdbb8c7ed27ed40a4c9d011280d22bf21a9c72'
  )
fi

prepare() {
  local _src_assets="${srcdir}/chromiumos-assets"

  _resolve_local_src
  if [[ -n "${_local_assets_dir}" ]]; then
    _src_assets="${_local_assets_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  tar -C "${_src_assets}" --exclude='./.git' -cf - \
    README.md images images_100_percent images_200_percent \
    | tar -C "${srcdir}/work" -xf -
}

check() {
  local _work="${srcdir}/work"
  test -s "${_work}/images/boot_message.png"
  test -s "${_work}/images/boot_message_light.png"

  local _frame
  for _frame in 01 02 03 04 05 06 07 08 09 10 11 12 13; do
    test -s "${_work}/images_100_percent/boot_splash_frame${_frame}.png"
    test -s "${_work}/images_200_percent/boot_splash_frame${_frame}.png"
  done

  # Ensure exact asset file count (28 PNGs) so upstream additions do not go unnoticed.
  local _png_count
  _png_count="$(find "${_work}/images" "${_work}/images_100_percent" "${_work}/images_200_percent" -type f | wc -l)"
  test "${_png_count}" -eq 28

  # Ensure zero font or GTK theme files are staged (provided by Arch packages).
  ! find "${_work}" \( -iname '*.ttf' -o -iname '*.otf' -o -iname '*.woff*' -o -iname '*adapta*' \) | grep -q .
}

package() {
  local _work="${srcdir}/work"
  local _dest="${pkgdir}/usr/share/chromeos-assets"

  install -Dm644 "${_work}/images/boot_message.png" \
    "${_dest}/images/boot_message.png"
  install -Dm644 "${_work}/images/boot_message_light.png" \
    "${_dest}/images/boot_message_light.png"

  local _frame
  for _frame in 01 02 03 04 05 06 07 08 09 10 11 12 13; do
    install -Dm644 "${_work}/images_100_percent/boot_splash_frame${_frame}.png" \
      "${_dest}/images_100_percent/boot_splash_frame${_frame}.png"
    install -Dm644 "${_work}/images_200_percent/boot_splash_frame${_frame}.png" \
      "${_dest}/images_200_percent/boot_splash_frame${_frame}.png"
  done

  install -Dm644 "${_work}/README.md" \
    "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
