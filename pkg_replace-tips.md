# Regarding Execution Speed

Starting with pkg_replace-20260121, we cached pkg query results in a file to improve execution speed.
This resulted in a speed increase of approximately 30% to 50%. Specifically, with the cache, pkg_replace -V became about twice as fast.

# About PKG_REPLACE_DB_DIR

Set the permissions for `PKG_REPLACE_DB_DIR` (default: `/var/db/pkg_replace`) to 775 and add yourself to the group.
This allows pkg_replace -V to run without root privileges.

# Method to save time by not building dependencies during build

Add the following to pkg_replace.conf.
This will add items stored in `PKGREPOSITORY` using `pkg add -A`.
However, note that consistency with dependencies may sometimes be lost.
To disable this, use `env NO_MISSING pkg_replace ...` to prevent execution.
