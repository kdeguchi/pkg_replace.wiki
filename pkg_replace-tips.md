# Regarding Execution Speed

Starting with pkg_replace-20260121, we cached `pkg query` results in cache files to improve execution speed.
This resulted in a speed increase of approximately 30% to 50%. Specifically, with the cache, `pkg_replace -V` became about twice as fast.

# About PKG_REPLACE_DB_DIR

Set the permissions for `PKG_REPLACE_DB_DIR` (default: `/var/db/pkg_replace`) to 775 and add yourself to the group.
This allows `pkg_replace -V` to run without root privileges.

# Method to save time by not building dependencies during build

Add the following to pkg_replace.conf.
This will add items stored in `PKGREPOSITORY` using `pkg add -A`.
However, note that consistency with dependencies may sometimes be lost.
To disable this, use `env NO_MISSING pkg_replace ...` to prevent execution.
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