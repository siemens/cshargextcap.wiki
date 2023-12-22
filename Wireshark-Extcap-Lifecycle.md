## Captured Packet Named Pipe

Wireshark passes an extcap the path to a named pipe using the `--fifo NAMEDPIPEPATH` CLI argument, in addition to the `--capture` argument.

## Signalling an Extcap the End of the Capture

> [Wireshark-dev: Re: [Wireshark-dev] How to stop extcap gracefully](https://www.wireshark.org/lists/wireshark-dev/202111/msg00024.html):
>
> Due to the nature of extcaps, they are not explicitly closed. Instead, you should monitor the created pipes. Dumpcap closes those pipes when the capture has finished. We do send them a kill signal, but due to the nature of the signal handling, this signal may be missed.
>
> The sure fire way is, if the pipe gets closed, end the extcap from the extcap side.

While this is the general idea, the details are _slightly different_ between the unix and Windows platforms.

### ...on Unix

- `SIGINT` from [`sync_pipe_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2210).

- `SIGTERM` from [`extcap_request_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1236).

- `SIGKILL` from [`extcap_terminate_cb`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1207): 

## ...on Windows

- in lieu of the unix `SIGINT` a Windows extcap gets sent a `"QUIT"` message via its "signal pipe", see [`signal_pipe_capquit_to_child`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2190). This is literally the `"QUIT"` sequence which should violate the signal pipe protocol where the first byte of any message should be an ASCII `"T"`. ...and if a Windows extcap doesn't use a signal message? 🤷🏼

- there doesn't seem to be any equivalent for Windows extcaps of the `SIGTERM` signalling used on unix.

- `TerminateProcess` instead of `SIGKILL`.

So the bottom line for extcaps on Windows is: check the pipe! `cshargextcap` does this by writing empty strings using [`syscall.Write`](https://pkg.go.dev/syscall#Write) from time to time and watching for an error to be returned, or not. This is basically what Wireshark developer Roland Knall pointed out in the mailing list reply linked to above (_nota bene:_ Roland is the one who wrote at least a great deal of the extcap interface to get the ball rolling, at least according to what I've been told at a SharkFest).

## References

- [How to properly finalize capture in a Wireshark extcap plugin?](https://seclists.org/wireshark/2020/Nov/83) (seclists.org/wireshark) – albeit slightly outdated in the details, gives a rough idea of the differences between extcap lifecycle on Windows versus unix-likes.