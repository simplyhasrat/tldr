# busctl list

> List peers on the D-Bus bus.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/busctl.html>.

- List all peers on the system bus:

`busctl list`

- List peers on the user bus:

`busctl list --user`

- List only unique names (`:number.number`):

`busctl list --unique`

- List only acquired (well-known) service names:

`busctl list --acquired`

- List only activatable peers that are not running yet:

`busctl list --activatable`

- Show the container each peer belongs to without truncating lines:

`busctl list --show-machine {{[-l|--full]}}`

- Output as JSON:

`busctl list --json {{short|pretty|off}}`

- Hide headers, footers, and paging:

`busctl list --no-legend --no-pager`
