# Static Outbound IP

Banks, payment providers and marketplaces often accept requests only from an IP address you told them about in advance. A static outbound IP sends your services' outgoing requests from one address that does not change; you give that address to the other side once.

Think of a company with a single switchboard number: whoever calls from inside, the other side always sees the same number. Services you do not switch on keep leaving from the cluster's ordinary addresses, which are not fixed.

Setup takes two steps: you choose once, for the organization, **where** the exit is, and then you turn the switch on for **each service** that should use it.

---

## Two Options

| | Komuta address | Your own server |
|---|---|---|
| **Address** | A fixed address Komuta reserves for you | The address of your own Linux server |
| **What you do** | Get it with one click | Run a one-line install command on your server |
| **When it fits** | You can give the other side a new address | You already have an allowlisted address and do not want to change it |
| **Fee** | For as long as you hold the address | While your services leave from your server; no extra fee if you also hold a Komuta address |

The console shows the current monthly fee before you confirm. The fee is counted by the hour and appears on your statement.

You can move between the two at any time. The change takes effect immediately and does not restart your services. Your Komuta address stays yours when you move to your own server.

---

## Which Services Can Use It

- The service must be on a **paid plan**. The switch cannot be turned on for a service on the free plan.
- The service must run on **Komuta's clusters**. It is not offered to services on clusters your organization connected itself.
- Services, jobs and cron jobs can use it. It cannot be turned on for API gateways.
- Choosing the exit, turning it off and releasing the address need the permission to change the organization's settings. Anyone who can edit a service can turn that service's switch on or off.

---

## 1. Choose the Exit for the Organization

In the console, open **Account → Static outbound IP** (`https://console.komuta.io/account/static-egress`).

### Komuta address

1. Press **Use a Komuta address**.
2. The confirmation shows the monthly fee. Confirm with **Take the address**.
3. Your address appears under **Your Komuta address**.

The address is your organization's until you release it. The same section has a ready-made message for your bank or marketplace, which you can copy in Turkish or English.

### Your own server

You need a 64-bit Linux server (amd64 or arm64) that uses systemd, and root or sudo on it. The server connects to Komuta **itself**: you do not open any inbound port on it; it only has to be able to make outgoing connections on port 443.

1. Under **Your server**, press **Create install command** and give the server a name you will recognise.
2. Komuta shows a one-line command. **Copy it right away:** it is shown only once, works only once, and is valid until the time shown in the dialog.
3. Run the command on your server. It installs a small agent and connects the server to Komuta.
4. The page shows **Connected** and your server's exit address. That address is measured with a real request sent through the tunnel.
5. Press **Use my own server**.

If your server connects to Komuta from one address and leaves for the internet from another, the page shows both and says which one to allowlist.

If you lose the command or it expires, create a new one; the new command replaces the unused one.

---

## 2. Turn the Switch On for a Service

1. Open the service and go to the **Network and ports** tab on **Configuration → Access & ports**.
2. Turn on the switch on the **Static outbound IP** card and confirm with **Turn on and redeploy**.

The service is redeployed and its outgoing requests start leaving from your organization's fixed address. Turning the switch off redeploys the service too.

The card also shows when the last request passed through the exit and how many passed in the last 24 hours. The number is approximate and a few minutes behind; it is not a bill.

---

## What Changes for Your Application

While the switch is on, Komuta writes the proxy settings to the service itself. You do not change your code; most HTTP clients use these variables on their own.

| Variable | What it does |
|---|---|
| `HTTPS_PROXY`, `HTTP_PROXY`, `https_proxy`, `http_proxy` | The exit your outgoing requests pass through |
| `NO_PROXY`, `no_proxy` | Addresses that do not go through the exit: your organization's other services and databases on Komuta |
| `NODE_USE_ENV_PROXY` | Makes Node.js read the variables above |
| `KOMUTA_EGRESS_PROXY_URL` | The exit's address and the service's own password. It is shown with the **Managed by Komuta** badge; its value is never shown, and it cannot be edited, deleted or copied |

Good to know:

- **Your own variables with these names are not in force.** While the switch is on, Komuta writes these names; the card lists the variables of yours that are not in force. Your own `NO_PROXY` entries are kept and added to Komuta's list.
- **Calls inside the cluster are not affected.** Connections to your other services and to your databases on Komuta do not go through the exit.
- **Only clients that use the proxy setting leave from the fixed address.** .NET, Go, Python, PHP (curl) and Ruby clients read these variables. Node.js needs 22.21 or later, or 24.5 or later. In environments that do not read them, such as Java, you set the proxy in your application yourself.
- **Only HTTP and HTTPS requests leave from the fixed address.** Other protocols, such as a direct connection to an outside database, SFTP or mail, do not use the proxy setting; those connections keep leaving from the cluster's ordinary addresses.
- **Ports 80 and 443 are open.** If you need another port, write to Komuta support; it is opened for your organization. Mail submission ports (25, 465, 587) are not opened.
- **Private network addresses cannot be reached through the exit.** It only passes requests to addresses on the internet.
- **The content of your HTTPS requests is not opened at the exit.** Encryption stays between your application and the other side.

### Check that it works

From the service's shell, send a request to an address that tells you where the request came from:

```bash
curl -s https://ifconfig.me
```

The address it returns should be the fixed address you see on the page. If it is, but the other side still sees your application's own requests coming from another address, the application's HTTP client is not using the proxy setting.

---

## Renewing the Proxy Password

Each service has its own password at the exit. If you think it leaked, press **Renew password** on the card. The service is redeployed with a new password. The old one keeps working until the time shown on the card, so no request is cut off. The password cannot be renewed again before that time.

---

## Turning It Off and Releasing the Address

**Turn off** closes the organization's exit:

- Every service that has its switch on gets it turned off and is redeployed without the proxy settings.
- The exit stays open for a few more minutes so that the pods being replaced keep working.
- Your Komuta address **stays yours**; when you turn the exit on again, the other side's allowlist still works. Its fee continues for as long as you hold it.

**Release the address** gives the address up for good:

- You cannot get the same address back. Everyone who allowlisted it has to be given a new address.
- The address's fee stops.
- An address in use cannot be released. Move to your own server or turn the exit off first; after turning it off, wait the few minutes until the exit has closed.

---

## Managing Your Own Server

- **If the server is not connected**, outgoing requests of the services that have their switch on are refused at the exit. They do not leave from another address, so the other side never sees an address it does not expect. If the server stays disconnected for more than a few minutes, Komuta sends a notification.
- **To update the agent or change the server**, create a new install command and run it on the server. It renews the agent and its identity and restarts the agent.
- **The agent is not a door into your server's internal network.** It refuses requests to private network addresses itself.
- **To detach the server**, first move to a Komuta address or turn the exit off, then press **Disconnect this server for good** on the page. To remove the agent from the server, run this on it:

```bash
sudo /usr/local/sbin/egress-agent-setup --uninstall
```

The command stops the agent and removes everything the install added; nothing else on your server is touched.

---

## Common Situations

| What you see | What it means | What to do |
|---|---|---|
| The switch cannot be turned on: "Not offered on the free plan" | The service is on the free plan | Move the service to a paid plan |
| "Choose an exit for the organization" on the service | The organization has not chosen a Komuta address or its own server yet | Choose it on **Account → Static outbound IP**, or ask an organization administrator to |
| The switch is on but there were no requests in the last 24 hours | The application is not using the proxy setting, or it made no outgoing requests | Run the check above; set the proxy in the application if needed |
| "Your own server" cannot be chosen | The server is not installed or not connected right now | Run the install command; if it is installed, check that the agent is running: `systemctl status egress-agent` |
| "Komuta stopped your organization's static outbound IP" | Komuta stopped the exit; nothing is charged while it is stopped | Write to Komuta support |
| "No Komuta address is free right now" | No address is ready to be given out. An address that is not ready is never given to you | Write to Komuta support; once a new address is opened you take it with the same button. The option to use your own server is not affected |
| "Not available for your organization" | The feature is not offered to your organization on this installation | Write to Komuta support |

---

## Stack and MCP

- **Stack:** writing `network.staticEgress: true` for a service, job or cron job makes the Stack turn that service's switch on; `false` turns it off. If you leave the field out, the console's setting is kept. The organization's choice of exit is not made in the manifest; it is made once in the console. Details: [Stack Manifest Reference](stack-manifest-reference.md).
- **MCP:** your assistant can read the state of the exit, change the exit and a service's switch with your approval, and create the install command for your own server. Tools: [Komuta MCP](mcp-tools.md).

---

## Komuta Installed on Your Own Infrastructure

If you run Komuta on your own infrastructure, the feature comes with the same version. The administrator of your installation sets up the exit and turns it on; on an installation where it is not turned on, the page says "Not available for your organization".

---

## Related Documentation

- [Access & Ports](services-ports.md) — The page that holds the service's switch.
- [Environment Variables](services-environment-variables.md) — The page that shows the variable Komuta manages.
- [Billing](billing.md) — Statements and payment.
- [Bandwidth Plans](bandwidth-plans.md) — How fast a service can send data out.
