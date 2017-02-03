When working with dynamic libraries, you can use `LD_LIBRARY_PATH` or `/etc/ld.so.conf*` files.

In the following, the way to work with the `/etc/ld.so.conf*` files is described.

You should edit the `/etc/ld.so.conf` file to include your pathes or alternatively create a file ending with `.conf` in the `/etc/ld.so.conf.d/` directory.

After having done that, you should execute the following to reconfigure:

    ldconfig