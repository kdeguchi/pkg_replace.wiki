# 実行スピードについて

pkg_replace-20260121 から実行スピードをあげるため、 `pkg query` の結果をファイルにキャッシュするようにした。
これにより30%から50%程度速くなった。
特に、キャッシュがあれば `pkg_replace -V` は2倍程度の速さになった。

# `PKG_REPLACE_DB_DIR`について

`PKG_REPLACE_DB_DIR`(何もしてなければ`/var/db/pkg_replace`)のパーミッションを 775 にしておいて、グループに自分を追加しておくとroot権限がなくても `pkg_replace -V` が実行できる。

# ビルド時に依存関係となるものをビルドせずに時間を節約する方法

pkg_replace.conf に以下のように追加する。
これで `PKGREPOSITORY` に保存してあるものは `pkg add -A`で追加される。
ただし、依存するものとの整合性が取れない場合もあるので注意する。
無効にしたいときは `env NO_MISSING pkg_replace ...` のようにすれば実行されない。

```
BEFOREBUILD= {
  '*' => '_missing_pkgs_add'
...
}
...
_missing_pkgs_add() {
  local overlay= missing_pkgs= builddeps= portdir= pkgname= file=
  istrue ${NO_MISSING} && return 0;
  for overlay in ${OVERLAYS} ${PORTSDIR}; do
    [ -f "${overlay}/${pkg_origin}/Makefile" ] && portdir="${overlay}/${pkg_origin}"  && break
  done
  builddeps=$( cd "${portdir}" && ${PKG_MAKE} build-depends-list )
  missing_pkgs=${builddeps}
  for portdir in ${builddeps}; do
    missing_pkgs=${missing_pkgs}' '$( cd ${portdir} && ${PKG_MAKE} run-depends-list )
  done
  missing_pkgs=$( echo ${missing_pkgs} | tr '[:space:]' '\n' | sort -u )
  for portdir in ${missing_pkgs}; do
    info "Checking ${portdir} ..."
    file="${PKG_REPLACE_DB_DIR}/$(md5 -s ${portdir}).pkgname"
    pkgname="$(get_query_from_file "${file}" || (cd ${portdir} && ${PKG_MAKE} -V PKGNAME))" || continue
    ${PKG_INFO} -q ${pkgname} && continue
    [ -f ${PKGREPOSITORY}/${pkgname}.pkg ] && ${PKG_ADD} -A ${PKGREPOSITORY}/${pkgname}.pkg
  done
}
```