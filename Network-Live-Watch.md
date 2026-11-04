# Network Live Watch

Watch an application while it runs, with no log file involved. The app listens for log events that NLog's
[`NLogViewer` target](https://github.com/NLog/NLog/wiki/NLogViewer-target) sends over UDP.

## 1. Configure the sending application

Add the target to its `NLog.config` and restart the application:

```xml
<target name="viewer" xsi:type="NLogViewer" address="udp://127.0.0.1:9999"
        includeScopeProperties="true" />
<logger name="*" minlevel="Trace" writeTo="viewer" />
```

- `includeScopeProperties="true"` fills the **Machine**, **Company**, **Username** and **Cid** columns. It is off by
  default.
- NLog 6: the target ships in the `NLog.Targets.Network` package. NLog 5 has it built in.

## 2. Start listening in the app

1. Open **Network Live Watch**.
2. Set the same port as in the config (the example uses `9999`).
3. Press **Start listening**.

The page shows the snippet for the port you chose, with a **Copy** button.

## 3. Choose who can send

- By default the app binds to the loopback address (`127.0.0.1`). It hears applications on this machine and opens no
  port to the network.
- Tick **all interfaces** to also accept events from other machines.

## Using the page

- Columns, filters, logger tree, auto-scroll freeze and the row detail dialog work as they do for a tailed file.
- **Machine** (sending machine) and **Application** (sending app) hold data from the sender.
- **Download** writes the captured events as `.log` lines. Load them again later from Overview or Explorer.
- The listener panel folds away once listening. Click its header to bring it back, for example to stop or to change
  the port.

## If nothing appears

- Check the port matches on both sides.
- Check the sending application was restarted after the config change.
- Watch the **N datagrams ignored** badge. It means something is arriving that is not an NLogViewer event.
- Make sure a firewall is not blocking UDP on that port, if the sender is on another machine.
