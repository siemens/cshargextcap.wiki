While the beginning of an extcap capture lifecycle is easy to understand (=gets started with `fifo` CLI argument), we need to talk about ... the death of extcaps. At some point, every extcap needs to go, especially when the user presses the big friendly "STOP" button.

## Captured Packet Named Pipe

Wireshark passes an extcap the path to a named pipe using the `--fifo NAMEDPIPEPATH` CLI argument, in addition to the `--capture` argument. That's where the extcap is supposed to stuff the captured packets into. And that's the simple part of the story, so let's move on to the dirty details.

## Signalling an Extcap the End of the Capture

> Roland Knall: [Wireshark-dev: Re: [Wireshark-dev] How to stop extcap gracefully](https://www.wireshark.org/lists/wireshark-dev/202111/msg00024.html) (27 Nov 2021 22:35:51 +0100):
>
> Due to the nature of extcaps, they are not explicitly closed. Instead, you should monitor the created pipes. Dumpcap closes those pipes when the capture has finished. We do send them a kill signal, but due to the nature of the signal handling, this signal may be missed.
>
> The sure fire way is, if the pipe gets closed, end the extcap from the extcap side.

As it turns out, this isn't exactly the full situation anymore, but more on it later.

> Roland Knall: [Wireshark-dev: Re: [Wireshark-dev] How to stop extcap gracefully](https://www.wireshark.org/lists/wireshark-dev/202111/msg00026.html) (27 Nov 2021 23:22:02 +0100):
>
> extcap programs work a little differently than capture interfaces, as such it was meant as a management system for piped input, where you have either a finite number of packets to send to wireshark or you have total control over what to send. **When you have sent all the information you wanted to send, you simply exit the program. If Wireshark closes the pipe before, we "should" cleanly exit due to the fact that dumpcap closes the control stream and terminates the program execution**, as we are running in a child-thread. We have seen in the past, that this might not always happen 100% [_emphasis ours_]

While this is the general idea, the details are _slightly different_ between the unix and Windows platforms.

### TL;DR

- Unix: Wireshark sends a `SIGTERM`. If the extcap doesn't terminate within 30s, Wireshark will then go for the kill, erm, `SIGKILL`. Wireshark unlinks the named pipe/fifo only **after** the extcap terminated/`SIGKILL`. So watching the named pipe/fifo to get closed on the reader end won't ever give the extcap the indication to terminate, as it will be already terminated by then.

- Windows: Wireshark does not send any signals on Windows. It will terminate the extcap process the hard way and only then remove the named pipe/fifo. Thus, watching the named pipe/fifo to get closed on the reader end currently is somewhat pointless, as the extcap won't ever live to tell.

This behavior applies to both Wireshark and `tshark`.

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

## Don't Check the Pipe

Considering the current implementation and its direction as of Wireshark 4.2, checking the pipe isn't useful: the extcap gets terminated before the pipe gets closed. On Linux, there's the signalling beforehand, on Windows there currently is no signalling (but there is discussion about sending break/ctrl-c events, but nothing has been implemented yet).

## References

- [How to properly finalize capture in a Wireshark extcap plugin?](https://seclists.org/wireshark/2020/Nov/83) (seclists.org/wireshark) – albeit slightly outdated in the details, gives a rough idea of the differences between extcap lifecycle on Windows versus unix-likes.
- [issue #17131: Wireshark has no way to properly cleanup in extcap plugin on Windows](https://gitlab.com/wireshark/wireshark/-/issues/17131) – still open at the time of writing. Mentions that the toolbar (signal) pipe mechanism doesn't see much traction, due to its complexity in multi-threading in a simple extcap just for proper wind-down. As for multi-threading, we have go routines, so it's more about the complexity of handling the toolbar protocol.