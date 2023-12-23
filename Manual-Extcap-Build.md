With a recent [Gopher](https://go.dev) under your Builder Belt evoke this magic while in the top-level directory of the `cshargextcap` repository:

```bash
go build -tags netgo,osusergo ./cmd/cshargextcap
```

This will create the `cshargextcap` binary (`cshargextcap.exe on Windows`) in your current directory. You then need to move the extcap binary into one of the directories where Wireshark looks for them. You can consult Wireshark's "About" dialog and then select the "Folders" tab. There, you'll find the system-wide and local directories searched for extcap plugin binaries.

When building for a different OS/architecture, use `GOOS=...` and/or `GOARCH=...` in front of the `go build` command as usual.
