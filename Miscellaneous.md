# Quick Tips

* The terminal in sudoSU is a normal Linux terminal. All SeisUnix programs, Python and the usual commands can be used in it.
* Right-click in the terminal to copy, paste or clear it. Clearing does not erase the history.
* Workflows are bash scripts in the `workflows` folder of a project. You can add your own `.sh` files there. sudoSU passes the input file as the first argument, so start with:

      #!/bin/bash
      infile="$1"
