## Captured Packet Named Pipe

Wireshark passes an extcap the path to a named pipe using the `--fifo NAMEDPIPEPATH` CLI argument, in addition to the `--capture` argument. That's where the extcap is supposed to stuff the captured packets into. And that's the simple part of the story, so let's move on to the dirty details.

## Signalling an Extcap the End of the Capture

> [Wireshark-dev: Re: [Wireshark-dev] How to stop extcap gracefully](https://www.wireshark.org/lists/wireshark-dev/202111/msg00024.html):
>
> Due to the nature of extcaps, they are not explicitly closed. Instead, you should monitor the created pipes. Dumpcap closes those pipes when the capture has finished. We do send them a kill signal, but due to the nature of the signal handling, this signal may be missed.
>
> The sure fire way is, if the pipe gets closed, end the extcap from the extcap side.

> [Wireshark-dev: Re: [Wireshark-dev] How to stop extcap gracefully](https://www.wireshark.org/lists/wireshark-dev/202111/msg00026.html):
>
> extcap programs work a little differently than capture interfaces, as such it was meant as a management system for piped input, where you have either a finite number of packets to send to wireshark or you have total control over what to send. **When you have sent all the information you wanted to send, you simply exit the program. If Wireshark closes the pipe before, we "should" cleanly exit due to the fact that dumpcap closes the control stream and terminates the program execution**, as we are running in a child-thread. We have seen in the past, that this might not always happen 100% [_emphasis ours_]

While this is the general idea, the details are _slightly different_ between the unix and Windows platforms.

### ...on Unix

1. `SIGINT` from [`sync_pipe_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2210). As this is related to the ["sync pipe"](https://www.wireshark.org/docs/wsdg_html_chunked/ChCaptureExtcap.html#_control_protocol) this most probably doesn't apply to extcaps that aren't using the control protocol feature (few seem to do, based on Roland Knapp's comments linked to above).

2. `SIGTERM` from [`extcap_request_stop`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1236). The `SIGTERM` gets sent regardless of control pipe or no (at least on a recent Wireshark 4.2.x).

3. grace period of [`EXTCAP_CLEANUP_TIMEOUT`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L58), that is, 30s.

4. `SIGKILL` from [`extcap_terminate_cb`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/extcap.c#L1207).

However, in view of the limited signalling available on the Windows platform and considering Roland Knapp's explainations linked to above, it might be the "easiest" way to stick with packet capture pipe monitoring. Until we collide with the macOS platform and its interpretation of famous POSIX SUSv3 syscalls... 🤦🏼

### ...on Windows

1. in lieu of the unix `SIGINT` a Windows extcap gets sent a `"QUIT"` message via its "signal pipe", see [`signal_pipe_capquit_to_child`](https://gitlab.com/wireshark/wireshark/-/blob/f863b276c3d78c83d934d822b4bdec5d7ada9b3b/capture/capture_sync.c#L2190). This is literally the `"QUIT"` sequence which should violate the signal pipe protocol where the first byte of any message should be an ASCII `"T"`. ...and if a Windows extcap doesn't use a signal message? 🤷🏼

2. there doesn't seem to be any equivalent for Windows extcaps of the `SIGTERM` signalling used on unix.

3. `TerminateProcess` instead of `SIGKILL`.

So the bottom line for extcaps on Windows is: check the pipe! `cshargextcap` does this by writing empty strings using [`syscall.Write`](https://pkg.go.dev/syscall#Write) from time to time and watching for an error to be returned, or not. This is basically what Wireshark developer Roland Knall pointed out in the mailing list reply linked to above (_nota bene:_ Roland is the one who wrote at least a great deal of the extcap interface to get the ball rolling, at least according to what I've been told at a SharkFest).

## Check the Pipe

In the end, and considering Roland Knapp's explainations linked to above, it's all about [[checking the packet capture pipe|Wireshark-Capture-Pipe-Read-End-Disconnect-("Breakage")]].

## References

- [How to properly finalize capture in a Wireshark extcap plugin?](https://seclists.org/wireshark/2020/Nov/83) (seclists.org/wireshark) – albeit slightly outdated in the details, gives a rough idea of the differences between extcap lifecycle on Windows versus unix-likes.
- [issue #17131: Wireshark has no way to properly cleanup in extcap plugin on Windows](https://gitlab.com/wireshark/wireshark/-/issues/17131) – still open at the time of writing. Mentions that the toolbar (signal) pipe mechanism doesn't see much traction, due to its complexity in multi-threading in a simple extcap just for proper wind-down. As for multi-threading, we have go routines, so it's more about the complexity of handling the toolbar protocol.