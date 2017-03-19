## Build requirements
* ncurses    -> UI
* libarchive -> archiving/extracting support
* pkg-config -> to manage libraries link in makefile
* bash-completion -> to get where to store bash autocompletion script
* glibc      -> to set locale, for inotify, and for mntent functions
* libudev    -> needed for devices/iso mount, and batteries polling
* git        -> to clone repo
* gettext    -> i18n support
* libmagic   -> files mimetype

## Optional compile time dependencies
* libcups   -> print support.
* libconfig -> config file parsing.
* libnotify    -> desktop notifications support.
* sd-bus (systemd >= 221)    -> needed for powermanagement inhibition functions, devices/iso mount and packages installation.

**Build options (to be passed to make)**
* CC={gcc/clang} to choose the compiler. By default, env CC will be used.
* DISABLE_LIBNOTIFY=1 to disable libnotify support.
* DISABLE_LIBCONFIG=1 to disable libconfig support.
* DISABLE_LIBSYSTEMD=1 to disable libsystemd (sd-bus) support.
* DISABLE_LIBCUPS=1 to disable libcups support.

## Runtime dependencies

**required:**
* ncurses, libarchive, glibc, libudev, libmagic plus every optional build dep if compiled with its support.

**optional:**
* xdg-utils to open files with correct program from within a desktop session.
* if compiled with sd-bus support: a message bus (dbus/kdbus) plus logind (for inhibition support), udisks2 (for mount support), packagekit (for packages installation support) and upower (to get AC (dis)connection events).