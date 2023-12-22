Within an extcap's lifecycle, the `cshargextcap` tries to detect when Wireshark disconnects its reading (consumer) end from the named pipe it passed the extcap at start. As it turns out, detecting on the producer/writer end of a named pipe that the consumer/reader has disconnected opens a can of worms.

## Linux

On Linux, there are at least two different working methods:

1. [`select(2)`](https://man7.org/linux/man-pages/man2/select.2.html) on the writing end of the named pipe to become **readable** (sic!) upon the consumer disconnecting. The write end must have been opened as `O_WRONLY`.
2. [`poll(2)`](https://man7.org/linux/man-pages/man2/poll.2.html) on the writing end for _no_ event and waiting for a `POLLERR` (and _not_ `POLLHUP`) to be returned for the writing end upon the consumer disconnecting.

## Windows

Windows needs a different strategy: luckily, writing zero bytes using [`syscall.Write`](https://pkg.go.dev/syscall#Write) doesn't get short-circuited and duly returns an error when the consumer/reader has disconnected, while not interfering with the packet capture data stream.

## macOS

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

```python
```

### Kqueue Pipe UNLINK

```python
```
