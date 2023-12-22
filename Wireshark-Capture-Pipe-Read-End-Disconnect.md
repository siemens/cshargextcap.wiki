Within an extcap's lifecycle, the `cshargextcap` tries to detect when Wireshark disconnects its reading (consumer) end from the named pipe it passed the extcap at start. As it turns out, detecting on the producer/writer end of a named pipe that the consumer/reader has disconnected opens a can of worms.

## Linux

On Linux, there are at least two different working methods:

1. [`select(2)`](https://man7.org/linux/man-pages/man2/select.2.html) on the writing end of the named pipe to become **readable** (sic!) upon the consumer disconnecting. The write end must have been opened as `O_WRONLY`.
2. [`poll(2)`](https://man7.org/linux/man-pages/man2/poll.2.html) on the writing end for _no_ event and waiting for a `POLLERR` (and _not_ `POLLHUP`) to be returned for the writing end upon the consumer disconnecting.

## Windows

Windows needs a different strategy: luckily, writing zero bytes using `syscall.Write` doesn't get short-circuited and properly returns an error when the consumer/reader has disconnected, while not interfering with the packet capture data stream.

## macOS
