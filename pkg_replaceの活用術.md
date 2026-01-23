# ビルド時の依存関係となるものはビルドせず時間短縮する方法

pkg_replace.conf に以下のように追加する。
これで `PKGREPOSITORY` に保存してあるものは `pkg add -A`で追加される。

BEFOREBUILD= {
  '*' => '_missing_pkgs_add'
...
}
...
_missing_pkgs_add() {
        local missing_pkgs= builddeps= portdir= pkgname= file=
        istrue ${NO_MY_MISSING} && return 0;
        builddeps=$( cd "$(get_overlay_dir ${pkg_origin})/${pkg_origin}" && ${PKG_MAKE} build-depends-list )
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
                [ -f ${PKGREPOSITORY}/${pkgname}.pkg ] &&
                        ${PKG_ADD} -A ${PKGREPOSITORY}/${pkgname}.pkg
        done
}