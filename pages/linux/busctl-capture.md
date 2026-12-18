# busctl capture

> Capture D-Bus traffic in pcapng format for tools like `wireshark`.
> Note: Binary capture output cannot be printed to a terminal, so `stdout` must be redirected to a file or pipe.
> More information: <https://www.freedesktop.org/software/systemd/man/latest/busctl.html>.

- Capture all system bus messages to a file (press `<Ctrl c>` to stop):

`busctl capture >{{path/to/capture.pcapng}}`

- Capture messages for specific services:

`busctl capture {{service1 service2 ...}} >{{path/to/capture.pcapng}}`

- Capture messages on the user bus:

`busctl capture --user >{{path/to/capture.pcapng}}`

- Filter captured messages with a D-Bus match rule:

`busctl capture --match "{{type='signal',interface='org.freedesktop.DBus'}}" >{{path/to/capture.pcapng}}`

- Limit captured message size in bytes (defaults to 4096):

`busctl capture --size {{65536}} >{{path/to/capture.pcapng}}`

- Stop after receiving a set number of messages:

`busctl capture {{[-N|--limit-messages]}} {{10}} >{{path/to/capture.pcapng}}`

- Stop after a timeout:

`busctl capture --timeout {{30s}} >{{path/to/capture.pcapng}}`
