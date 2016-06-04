## Install instructions:

*Archlinux users can install ncursesFM from aur*: https://aur.archlinux.org/packages/ncursesfm-git/

On Ubuntu install required packages:

    # apt-get install libncursesw5-dev libarchive-dev pkg-config git build-essential libudev-dev bash-completion gettext libmagic-dev

Optional:

    # apt-get install libcups2-dev libconfig-dev libx11-dev libsystemd-dev

Clone the repo and move inside new dir, then:

    $ make
    # make install

To remove, just move inside the folder and run:

    # make uninstall

make {install/uninstall} require root privileges unless you specify a $DESTDIR variable to install/uninstall targets. Be aware that it will disable bash autocompletion script (you can still source it manually), config file support, image previewer and i18n support, unless you do as described below.    
Makefile ships a "local" target, that will let you test every ncursesFM features without even installing it. Just run:  

    $ make local
    $ ./ncursesFM

And you can enjoy (i hope) ncursesFM.

Moreover, makefile ships a "debug" target too. If you encounter any issue while testing, please run a  

    $ make debug

then send me a proper gdb's bt.