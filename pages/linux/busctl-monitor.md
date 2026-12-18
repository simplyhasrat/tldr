# busctl monitor

> Monitor D-Bus traffic in real time.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/busctl.html>.

- Watch all messages on the system bus (press `<Ctrl c>` to stop):

`busctl monitor`

- Watch messages for specific services:

`busctl monitor {{service1 service2 ...}}`

- Watch messages on the user bus:

`busctl monitor --user`

- Filter messages with a D-Bus match rule:

`busctl monitor --match "{{type='signal',interface='org.freedesktop.DBus'}}"`

- Stop after receiving a set number of messages:

`busctl monitor {{[-N|--limit-messages]}} {{10}}`

- Stop after a timeout:

`busctl monitor --timeout {{30s}}`

- Output messages as JSON:

`busctl monitor --json {{short|pretty|off}}`
