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
* libx11    -> check whether ncursesFM is started in a X environment or not, and xdg-open support.
* sd-bus (systemd >= 221)    -> needed for powermanagement inhibition functions, devices/iso mount and packages installation.

**Build options (to be passed to make)**
* CC={gcc/clang} to choose the compiler. By default, env CC will be used.
* DISABLE_LIBX11=1 to disable libx11 support.
* DISABLE_LIBCONFIG=1 to disable libconfig support.
* DISABLE_LIBSYSTEMD=1 to disable libsystemd (sd-bus) support.
* DISABLE_LIBCUPS=1 to disable libcups support.

## Runtime dependencies

**required:**
* ncurses, libarchive, glibc, libudev, libmagic plus every optional build dep if compiled with its support.

**optional:**
* if compiled with libx11 support: xdg-utils.
* if compiled with sd-bus support: a message bus (dbus/kdbus) plus logind (for inhibition support), udisks2 (for mount support), packagekit (for packages installation support) and upower (to get AC (dis)connection events).
* w3m to display image in terminal window because ncursesFM internally uses w3mimgdisplay.