# Imugi-Panel-RPM-DEB

RPM/DEB self-contained packages for the web-based administration panel for the **mieru/mita** proxy server.

- **Imugi-Panel:** https://github.com/FJCrux/Imugi-Panel
- **mita** (the server component): https://github.com/enfein/mieru

**Dependencies:** [mita](https://github.com/enfein/mieru/releases)

```
WorkingDirectory=/usr/local/imugi-panel
EnvironmentFile=/usr/local/imugi-panel/imugi-panel.env
ExecStart=/usr/local/imugi-panel/imugi-panel
```
![](https://github.com/AKotov-dev/Imugi-Panel-RPM-DEB/blob/main/dashboard.png)

After installing the `mita` and `imugi-panel` packages on your server, enable the panel service and restart it:

```
systemctl enable imugi-panel; systemctl restart imugi-panel
```

Check the status of the `imugi-panel` service and copy the credentials displayed in its output for your first login (similar to the following):

```
systemctl status imugi-panel
...
==============================================
 Panel admin created
   username: admin
   password: SpiTL2J5oLe7vdkA
 Change it in Settings after first login.
```

Forward the panel's local port `8686` on the server to a local port on your computer, for example `2222`, using an SSH tunnel. Then open the panel in your browser at:

`http://127.0.0.1:2222`

```
ssh -p 22022 -L 2222:127.0.0.1:8686 user@YOUR_VPS_IP
```

- **`-p 22022`** — the SSH port on your server.
- **`-L 2222:127.0.0.1:8686`** — forwards port `8686` on the VPS to local port `2222` on your computer.

For convenient and automated connections, you can use [MyTunnel](https://github.com/AKotov-dev/MyTunnel).

- Enter the previously obtained `username` and `password` to log in to the administration panel.
- **Settings → Server:** Enter your public address in the **Public address (for client apps)** field and save the changes.
- **Settings → Panel Administrator:** You can change the administrator's `username` and `password` here.
- **Users → Add User:** Enter a username and save.
- In the user's row, click **Connect → Manual Import**. Copy the `mierus://...` link to your clipboard or scan the QR code.
- You can paste the copied link into a client such as [Hiddify](https://github.com/AKotov-dev/Hiddify-RPM), Exclave, and others.
- Connect and enjoy!

