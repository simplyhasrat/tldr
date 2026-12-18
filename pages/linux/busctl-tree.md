# busctl tree

> Show an object tree of one or more D-Bus services.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/busctl.html>.

- Show object trees for all well-known services on the system bus:

`busctl tree`

- Show the object tree for specific services:

`busctl tree {{service1 service2 ...}}`

- Show object trees on the user bus:

`busctl tree --user`

- Print a flat list of object paths instead of a tree:

`busctl tree {{service1 service2 ...}} --list`

- Query a service on a remote host over SSH:

`busctl tree {{service}} {{[-H|--host]}} {{user@hostname}}`

- Query a service inside a local container:

`busctl tree {{service}} {{[-M|--machine]}} {{container_name}}`
