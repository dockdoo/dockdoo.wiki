# Dockdoo Documentation and procedures

`dockdoo` is a tool for running basic maintenance tasks for Dockerized Odoo Base (dooba) instances. Use `dockdoo -h` for help.

You can also use it with `parallel-ssh` for updating or rebuilding many _dooba_ instances at once.

## parallel-ssh examples

`parallel-ssh -i -h host_file --timeout 0 'dockdoo -v 11 -d prod -t rebuild' | grep root@`
* `-i` Display standard output and standard error as each host completes
* `-h` Read hosts from the given host_file
* `--timeout 0` will not timeout any connections
* `|grep root@` clean-up the output if your hosts list has that pattern