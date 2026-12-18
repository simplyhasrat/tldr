# busctl introspect

> Show interfaces, methods, properties, and signals of a D-Bus object.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/busctl.html>.

- List interfaces, methods, properties, and signals for an object:

`busctl introspect {{service}} {{path/to/object}}`

- Limit output to a single interface:

`busctl introspect {{service}} {{path/to/object}} {{interface_name}}`

- Introspect an object on the user bus:

`busctl introspect {{service}} {{path/to/object}} --user`

- Output raw XML instead of a formatted table:

`busctl introspect {{service}} {{path/to/object}} --xml-interface`

- Print without headers, footers, or a pager:

`busctl introspect {{service}} {{path/to/object}} --no-legend --no-pager`

- Introspect an object on a remote host over SSH:

`busctl introspect {{service}} {{path/to/object}} {{[-H|--host]}} {{user@hostname}}`
