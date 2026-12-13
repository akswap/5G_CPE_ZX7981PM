# Enable LAN SSH on ZX7981PM without flashing

Tested on ZX7981PM firmware `9.9.3-20261026-120712` with LuCI available. The router already includes the Dropbear SSH service. This procedure starts it from the local network using temporary Telnet access.

## 1. Connect and open LuCI

Connect the PC to the PM over LAN or its Wi-Fi. Use a trusted local network because Telnet sends credentials in plaintext. The factory default LAN address is `192.168.88.1`. If you changed it, use your configured address in every step. The tested unit used the custom address `192.168.16.1`.

Open [LuCI on the PM](http://192.168.88.1/cgi-bin/luci/) and sign in with your router credentials. Go to **System → Startup**. Find **telnet** and click **Start**. This is a temporary step.

## 2. Enable and start Dropbear

In Windows PowerShell, confirm port 23 is reachable:

```powershell
Test-NetConnection 192.168.88.1 -Port 23
```

Open PuTTY, set **Connection type** to **Telnet**, enter `192.168.88.1` and port `23`, and click **Open**. If Windows Telnet Client is already installed, you can use `telnet 192.168.88.1 23` instead. Log in with the router's existing root credentials.

In the router shell, check the Dropbear configuration:

```sh
uci show dropbear
```

On the tested build the section is named `main`. For LAN-only listening, bind that instance to the logical interface `lan`. Then enable the service at boot and start it:

```sh
uci set dropbear.main.Interface='lan'
uci commit dropbear
/etc/init.d/dropbear enable
/etc/init.d/dropbear start
```

If `uci show dropbear` reports a different section or port, verify it before proceeding. Keep this Telnet session open until a separate SSH login succeeds.

## 3. Verify SSH from a new window

In a separate PowerShell window, run:

```powershell
Test-NetConnection 192.168.88.1 -Port 22
ssh root@192.168.88.1
```

Verify the SSH host fingerprint if prompted. If SSH reports a changed host key, verify it on the router before updating your PC's saved key. Once logged in, run:

```sh
whoami
ubus call system board
/etc/init.d/dropbear enabled && echo 'Dropbear starts at boot'
```

Confirm the account is `root` and the router identifies as ZX7981PM.

## 4. Stop and disable Telnet

From the **verified SSH session**, run:

```sh
/etc/init.d/telnet stop
/etc/init.d/telnet disable
```

You can also use **Stop** and **Disable** for **telnet** in **LuCI → System → Startup**. On the PC, confirm Telnet is closed and SSH is still reachable:

```powershell
Test-NetConnection 192.168.88.1 -Port 23
Test-NetConnection 192.168.88.1 -Port 22
```

For port 23, expect `TcpTestSucceeded : False`. For port 22, expect `True`. After your next normal reboot, repeat both checks to confirm the boot settings.
