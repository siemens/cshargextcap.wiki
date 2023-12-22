## Captured Packet Named Pipe

Wireshark passes an extcap the path to a named pipe using the `--fifo NAMEDPIPEPATH` CLI argument, in addition to the `--capture` argument.

## Signalling an Extcap on Unix

- `SIGINT` from [`sync_pipe_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2210).

- `SIGTERM` from [`extcap_request_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1236).

- `SIGKILL` from [`extcap_terminate_cb`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1207): 

## Signalling an Extcap on Windows

- in lieu of the unix `SIGINT` a Windows extcap gets sent a `"QUIT"` message via its "signal pipe", see [`signal_pipe_capquit_to_child`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2190). This is literally the `"QUIT"` sequence which should violate the signal pipe protocol where the first byte of any message should be an ASCII `"T"`.

- there doesn't seem to be any equivalent for Windows extcaps of the `SIGTERM` signalling used on unix.

- `TerminateProcess` instead of `SIGKILL`.

## References

- [How to properly finalize capture in a Wireshark extcap plugin?](https://seclists.org/wireshark/2020/Nov/83) (seclists.org/wireshark) – albeit slightly outdated in the details, gives a rough idea of the differences between extcap lifecycle on Windows versus unix-likes.