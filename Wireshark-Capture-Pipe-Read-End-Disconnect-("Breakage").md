Within an extcap's lifecycle, the `cshargextcap` tries to detect when Wireshark disconnects its reading (consumer) end from the named pipe it passed the extcap at start. As it turns out, detecting on the producer/writer end of a named pipe that the consumer/reader has disconnected opens a can of worms.

## Named Pipes Becoming Readable (POSIX SUSv3)

Highly recommended reading: [select would indicate pipe is readable when there's no data in pipe and write end is closed?](https://unix.stackexchange.com/questions/591959/select-would-indicate-pipe-is-readable-when-theres-no-data-in-pipe-and-write-en). This StackExchange question cites from Michael Kerrisk's highly recommended [The Linux Programming Interface](https://man7.org/tlpi/) regarding `select()` and `poll()` indications on the read as well as write end, for different combinations of enough buffer available and/or the other end being not connected/disconnected. Notably:

- table 63-5 doesn't mention the writing end becoming _readable_ for `select()` upon the reader disconnecting.
- table 63-5 mentions `poll()` returning `POLLOUT | POLLERR` upon the reading disconnecting. Except that macOS doesn't implement this behavior.

## Go and SIGPIPE

According to the [`os/signal`](https://pkg.go.dev/os/signal#hdr-SIGPIPE) package documentation: per default, `SIGPIPE` for the file descriptor numbers 1 and 2 will exit the program (and thus extcap plugin). A `SIGPIPE` on any other file descriptor will take no action, and the corresponding write will fail with `EPIPE`. When using `signal.Notify` on `SIGPIPE`, then the file descriptor doesn't matter anymore, and the signal will be delivered to the notification channel regardless of file descriptor number.


## `cshargextcap` and SIGPIPE

`cshargextcap` goes with the default Go setup, that is, writing to especially the Wireshark capture pipe/fifo will cause the affected write calls to return `EPIPE`. In particular, the plugin won't be prematurely aborted (unless Wireshark closes the stdout/stderr fifos on file descriptors 1 and 2 of the extcap).

## Linux

On Linux, there are at least two different working methods:

1. [`select(2)`](https://man7.org/linux/man-pages/man2/select.2.html) on the writing end of the named pipe to become **readable** (sic!) upon the consumer disconnecting. The write end must have been opened as `O_WRONLY`.
2. [`poll(2)`](https://man7.org/linux/man-pages/man2/poll.2.html) on the writing end for _no_ event and waiting for a `POLLERR` (and _not_ `POLLHUP`) to be returned for the writing end upon the consumer disconnecting.

## Windows

Windows needs a different strategy: luckily, writing zero bytes using [`syscall.Write`](https://pkg.go.dev/syscall#Write) doesn't get short-circuited and duly returns an error when the consumer/reader has disconnected, while not interfering with the packet capture data stream.

## macOS

There's only the workaround of waiting for the named pipe supplied by Wireshark to an extcap to be unlinked in the filesystem. Neither `select()` nor `poll` strategies work on macOS. On top of this, the strategy as documented by Apple in their man page for [kqueue](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/kqueue.2.html) does **not** work on at least macOS 12.x.

## Strategies

Following are simple tests written in Python – and no, Go is **not** like Python, unless you regard the use curly brackets as being "like Python" (or "like C") for what it is worth.

### Poll

```python
# pype-poll.py

# On Linux, when Wireshark disconnects from the reading end of the packet
# capture pipe, the writing end of the extcap reports a POLLERR. Unfortunately,
# macOS seems to be broken, as it never reports a POLLERR on the writing end
# after the last consumer disconnected.

import os
import tempfile
import atexit
import shutil
import time
import select

def writer(fifoname):
    print("writer: start...")
    wfd = os.open(fifoname, os.O_WRONLY)
    poller = select.poll()
    poller.register(wfd, select.POLLERR)
    poll = poller.poll(4.0*1000)
    if len(poll) == 0:
        print("ERROR: timed out, disconnect not detected")
        return
    print("reader has disconnected", poll)

def reader(fifoname):
    print("reader: start...")
    rfd = os.open(fifoname, os.O_RDONLY)
    print("sleeping...")
    time.sleep(2.0)
    os.close(rfd)
    print("reader closed")

def cleanup(tmpdir):
    print("removing", tmpdir)
    shutil.rmtree(tmpdir)

tmpdir = tempfile.mkdtemp(prefix="pype-")
fifoname = os.path.join(tmpdir, "fifo")
print("named pipe", fifoname)
os.mkfifo(fifoname, 0o600)
atexit.register(cleanup, tmpdir)

childpid = os.fork()
atexit.unregister(cleanup)
if childpid == 0:
    writer(fifoname)
else:
    atexit.register(cleanup, tmpdir)
    reader(fifoname)
    atexit.unregister(cleanup)
    cleanup(tmpdir)
    print("waiting for writer to terminate...")
    os.waitpid(childpid, 0)
```

### Fstat

In this particular usecase of an extcap named pipe we know that Wireshark ultimatively unlinks the named pipe on the filesystem. We simply query the number of hard links still present from time to time, waiting for the number to drop to zero. Due to the polling not the most elegant workaround, but at least works on macOS.

```python
# pype-fstat.py

# Queries the number of hard links on the named pipe and wait for the number to
# drop to zero as Wireshark unlinks the named pipe upon stopping the capture
# from an extcap. Works at least on macOS.

import os
import tempfile
import atexit
import shutil
import time
import select

def writer(fifoname):
    print("writer: start...")
    wfd = os.open(fifoname, os.O_WRONLY)
    t = 0
    wait = 0.250 # ms
    while t <= 4.0:
        stat = os.fstat(wfd)
        if stat.st_nlink == 0:
            print("reader has disconnected")
            return
        t+=wait
        time.sleep(wait)
    print("ERROR: timed out, disconnect not detected")

def reader(fifoname):
    print("reader: start...")
    rfd = os.open(fifoname, os.O_RDONLY)
    print("sleeping...")
    time.sleep(2.0)
    os.close(rfd)
    print("reader closed")

def cleanup(tmpdir):
    print("removing", tmpdir)
    shutil.rmtree(tmpdir)

tmpdir = tempfile.mkdtemp(prefix="pype-")
fifoname = os.path.join(tmpdir, "fifo")
print("named pipe", fifoname)
os.mkfifo(fifoname, 0o600)
atexit.register(cleanup, tmpdir)

childpid = os.fork()
atexit.unregister(cleanup)
if childpid == 0:
    writer(fifoname)
else:
    atexit.register(cleanup, tmpdir)
    reader(fifoname)
    atexit.unregister(cleanup)
    cleanup(tmpdir)
    print("waiting for writer to terminate...")
    os.waitpid(childpid, 0)
```

### Kqueue EOF

The one that doesn't work as advertised by macOS. Maybe we're holding it wrong?

```python
# pype-kq-eof.py

# https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/kqueue.2.html
# says:
#
#   EVFILT_WRITE   Takes a file descriptor as the identifier, and returns
#                  whenever it is possible to write to the descriptor.  For
#                  sockets, pipes and fifos, data will contain the amount of
#                  space remaining in the write buffer.  The filter will set
#                  EV_EOF when the reader disconnects, and for the fifo case,
#                  this may be cleared by use of EV_CLEAR. 
#
# However, the example below never sees an EV_EOF despite the macOS
# documentation claiming so (at least on 12.7.2).

import os
import tempfile
import atexit
import shutil
import time
import select

def writer(fifoname):
    print("writer: start...")
    wfd = os.open(fifoname, os.O_WRONLY)
    kq = select.kqueue()
    change_list = [
        select.kevent(
            flags=select.KQ_EV_ADD|select.KQ_EV_EOF|select.KQ_EV_ERROR,
            filter=select.KQ_FILTER_WRITE,
            ident=wfd,
        )
    ]
    events = kq.control(change_list, 0, 0.0)
    if len(events) != 0:
        print("didn't expect the Spanish Inquisition", events)
        return
    wait = 0.250 # ms
    t = 0
    while t <= 4.0:
        events = kq.control(None, 42, 0)
        if len(events) != 0 and events[0].flags & (select.KQ_EV_EOF|select.KQ_EV_EOF) != 0:
            print("reader has disconnected", events)
            return
        print(events)
        t+=wait
        time.sleep(wait)
    print("ERROR: timed out, disconnect not detected")

def reader(fifoname):
    print("reader: start...")
    rfd = os.open(fifoname, os.O_RDONLY)
    print("sleeping...")
    time.sleep(2.0)
    os.close(rfd)
    print("reader closed")

def cleanup(tmpdir):
    print("removing", tmpdir)
    shutil.rmtree(tmpdir)

tmpdir = tempfile.mkdtemp(prefix="pype-")
fifoname = os.path.join(tmpdir, "fifo")
print("named pipe", fifoname)
os.mkfifo(fifoname, 0o600)
atexit.register(cleanup, tmpdir)

childpid = os.fork()
atexit.unregister(cleanup)
if childpid == 0:
    writer(fifoname)
else:
    atexit.register(cleanup, tmpdir)
    reader(fifoname)
    atexit.unregister(cleanup)
    cleanup(tmpdir)
    print("waiting for writer to terminate...")
    os.waitpid(childpid, 0)
```

### Kqueue Pipe UNLINK

The macOS workaround...

```python
# pype-kq-vnode-delete.py

# Wireshark unlinks the named pipe passed to an extcap after it has disconnected
# on stop from the reading end. While macOS' kqueue seems to be broken with
# respect to EVFILT_WRITE and EV_EOF on disconnecting named pipe readers, it at
# least works with respect to unlinking the named pipe in the file system.

import os
import tempfile
import atexit
import shutil
import time
import select

def writer(fifoname):
    print("writer: start...")
    wfd = os.open(fifoname, os.O_WRONLY)
    kq = select.kqueue()
    change_list = [
        select.kevent(
            flags=select.KQ_EV_ADD,
            filter=select.KQ_FILTER_VNODE,
            fflags=select.KQ_NOTE_DELETE,
            ident=wfd,
        )
    ]
    events = kq.control(change_list, 0, 0.0)
    if len(events) != 0:
        print("didn't expect the Spanish Inquisition", events)
        return
    events = kq.control(None, 42, 4.0)
    if len(events) != 0:
        print("reader has disconnected", events)
        return
    print("ERROR: timed out, disconnect not detected")

def reader(fifoname):
    print("reader: start...")
    rfd = os.open(fifoname, os.O_RDONLY)
    print("sleeping...")
    time.sleep(2.0)
    os.close(rfd)
    print("reader closed")

def cleanup(tmpdir):
    print("removing", tmpdir)
    shutil.rmtree(tmpdir)

tmpdir = tempfile.mkdtemp(prefix="pype-")
fifoname = os.path.join(tmpdir, "fifo")
print("named pipe", fifoname)
os.mkfifo(fifoname, 0o600)
atexit.register(cleanup, tmpdir)

childpid = os.fork()
atexit.unregister(cleanup)
if childpid == 0:
    writer(fifoname)
else:
    atexit.register(cleanup, tmpdir)
    reader(fifoname)
    atexit.unregister(cleanup)
    cleanup(tmpdir)
    print("waiting for writer to terminate...")
    os.waitpid(childpid, 0)
```
