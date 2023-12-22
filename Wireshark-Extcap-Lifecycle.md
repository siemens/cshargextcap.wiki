## Captured Packet Named Pipe

Wireshark passes an extcap the path to a named pipe using the `--fifo NAMEDPIPEPATH` CLI argument, in addition to the `--capture` argument.

## Stopping a Capture

When a Wireshark user stops a capture involving an extcap, Wireshark sends a `SIGINT` to the extcap (child) process; see [`sync_pipe_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2210). At some point Wireshark then goes for the `SIGKILL` regarding the extcap, see [`extcap_terminate_cb`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1207).
