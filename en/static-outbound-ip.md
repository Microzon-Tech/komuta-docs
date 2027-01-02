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

### A second server

With one server, your services' outgoing requests fail for as long as that server is down or has lost its connection. A second server takes over by itself while the first is not connected, and the requests go back by themselves when the first is connected again.

1. Under **Second server**, press **Add a second server** and give it a name.
2. Run the install command on **another machine** than your first server; on the same machine it would replace the first. Any other Linux server (amd64 or arm64) will do, better at another site.

Good to know:

- **It leaves from its own address.** The page shows that address. Have it allowlisted as well: until it is, whoever accepts only your first address refuses the requests that leave from the second server.
- **It reaches its own network.** A database on a private network is reached only through a server on that network, and each server lets through only the destinations you allowed on it.
- **A service can leave from it all the time**, not only while the first is away; see [Which Server a Service Leaves From](#which-server-a-service-leaves-from).
- **It adds no fee.** The fee for leaving from your own server is charged once for the organization, however many servers you connect.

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
| `JAVA_TOOL_OPTIONS` | The JVM's proxy settings, added after the value you or your image already set there |
| `KOMUTA_EGRESS_PROXY_URL` | The exit's address and the service's own password. It is shown with the **Managed by Komuta** badge; its value is never shown, and it cannot be edited, deleted or copied |

Good to know:

- **Your own variables with these names are not in force.** While the switch is on, Komuta writes these names; the card lists the variables of yours that are not in force. Your own `NO_PROXY` entries are kept and added to Komuta's list, and your own `JAVA_TOOL_OPTIONS` stays in force with the proxy settings added to it.
- **Calls inside the cluster are not affected.** Connections to your other services and to your databases on Komuta do not go through the exit.
- **Only clients that use the proxy setting leave from the fixed address.** .NET, Go, Python, PHP (curl) and Ruby clients read these variables. Node.js needs 22.21 or later, or 24.5 or later.
- **Java does not read these variables, so Komuta sets the JVM's own proxy settings.** They are added to `JAVA_TOOL_OPTIONS`, after whatever you or your image already put there; Java's own HTTP clients and the libraries that follow the JVM's proxy settings then use the exit without a change. A library that ignores them (Apache HttpClient unless it is built to use system properties) needs the proxy set in the application. If you keep `JAVA_TOOL_OPTIONS` as a secret, Komuta cannot add to it: store it as a plain variable, or set the proxy in the application. On a service whose card says choosing addresses is not available, Komuta does not set this either.
- **Only HTTP and HTTPS requests leave from the fixed address on their own.** A database driver, SFTP and other TCP connections do not use the proxy setting; you register those destinations on the service, see [Databases and Other TCP Connections](#databases-and-other-tcp-connections). Mail is not carried.
- **Ports 80 and 443 are open.** Through your own server, a destination you register is open on its own port. From a Komuta address, a registered destination on another port is opened for your organization by Komuta on request, and so is another port for HTTP or HTTPS requests: write to Komuta support. Mail submission ports (25, 465, 587) are not opened.
- **Private network addresses cannot be reached through a Komuta address.** It only passes requests to addresses on the internet. Through your own server, the destinations you allow on that server can be reached; see [A destination on your own server's network](#a-destination-on-your-own-servers-network).
- **The content of your HTTPS requests is not opened at the exit.** Encryption stays between your application and the other side.

### Check that it works

From the service's shell, send a request to an address that tells you where the request came from:

```bash
curl -s https://ifconfig.me
```

The address it returns should be the fixed address you see on the page. If it is, but the other side still sees your application's own requests coming from another address, the application's HTTP client is not using the proxy setting.

If the service sends only the addresses you listed through the exit, this check shows the fixed address only when `ifconfig.me` is on your list. Otherwise, look at the number of requests on the card after your application has called a listed address.

---

## Choosing Which Calls Use the Fixed Address

When the switch is on, every HTTP and HTTPS call the service makes to the internet leaves from the fixed address. If only some destinations need it, the bank's API for example, list them; everything else then goes out the usual way.

1. Open the service's **Static outbound IP** card (**Configuration → Access & ports → Network and ports**).
2. Under **Which calls use the fixed address**, choose **Only the addresses I list**.
3. Write one address per line.
4. Press **Save**. If the switch is on, the service is redeployed with the new setting. If it is off, the choice is only saved and applies when you turn the switch on.

```text
api.bank.example
*.partner.example
203.0.113.10
gateway.partner.example:8443
```

| You write | What it covers |
|---|---|
| A host name: `api.bank.example` | That name, on ports 80 and 443 |
| A wildcard: `*.partner.example` | Every name under `partner.example`, but not `partner.example` itself |
| An IP address: `203.0.113.10` | That address; an IPv6 address goes in brackets |
| With a port: `gateway.partner.example:8443` | That one port only |

Good to know:

- **Up to 64 addresses for a service.**
- **A port other than 80 and 443** works only after Komuta has opened it for your organization; write to Komuta support.
- **Each pod carries at most 150 outbound HTTP and HTTPS connections at a time** while the switch is on, whichever way they leave; the card shows the number for your service. When that many are open, a connection that has been idle for about a minute is closed to make room for a new call. A new call is refused (HTTP 503) only when all of them are busy.
- **One large download or upload to a far-away address that is not on your list is slower** while the switch is on: about 30 Mbit/s for a download and 60 for an upload to a server 50 ms away, and about half of that to one 100 ms away, on another continent for example. Eight such transfers run at that speed at the same time; one more runs at a few Mbit/s until one of them ends. The nearer the address, the smaller the difference; short calls are not affected.
- **If the card says choosing addresses is not available for the service**, all of its outbound calls use the fixed address while the switch is on.

---

## Databases and Other TCP Connections

A database driver does not read the proxy settings, so a connection to an outside database, an SFTP server or another TCP service does not leave from the fixed address on its own. You register those destinations on the service, and Komuta carries the connections to them through the exit as they are.

Think of a direct line on the same switchboard: the application dials the name it always dialled, and the other side still sees the company's one number.

1. Open the service's **Static outbound IP** card (**Configuration → Access & ports → Network and ports**).
2. Under **Databases and other TCP connections**, write one destination per line: the server's name or IP address, a colon and the port.
3. Press **Save**. If the switch is on, the service is redeployed with the new list. If it is off, the list is only saved and applies when you turn the switch on.

```text
db.partner.example:5432
192.168.0.224:1433
```

### What the application connects to

| You registered | What you write in the connection string |
|---|---|
| A name: `db.partner.example:5432` | The same name and port as before. Nothing changes. |
| An IP address: `192.168.0.224:1433` | The name the card shows for it, `ip-192-168-0-224.egress.internal`, and the same port. |

An address gets a name because the connection has to be led to the exit inside the service, and only a name can be led somewhere else. The name works only inside that service; it stays the same when you add or remove other destinations. The card has a button that copies it.

Encryption stays between your application and the server; nothing is opened on the way. If your application checks the server's certificate and you connect through the name the card shows, tell the driver which name the certificate carries:

- **SQL Server:** `HostNameInCertificate=<name on the certificate>`, or `TrustServerCertificate=True`.
- **PostgreSQL:** `sslmode=verify-ca`.

A destination you registered by its own name needs none of this: the certificate is checked against the same name as before. That is also the way for a driver that has no such setting, FreeTDS for one: register the destination by the name on its certificate rather than by its address.

### A destination on your own server's network

A database that sits on a private network (an address such as `10.x` or `192.168.x`) can be reached only when your organization leaves from **your own server**, and only if that server is on the same network. A Komuta address is out on the internet and has no way in; the card says so when you add such an address.

Your server opens its own network only for the destinations you allow on it. The card shows the command for each one; run it once on each server you connected:

```bash
sudo /usr/local/sbin/egress-agent-setup --allow 192.168.0.224:1433
```

- It takes effect at once; the agent is not restarted and open connections are not cut.
- A name that only your network knows can be registered too. It is looked up on your server; allow it the same way, with the name in place of the address.
- A destination out on the internet needs no command.
- **If you have a second server, run the command on each server that can reach the destination.** Each server decides for itself what it lets through. While the server the service leaves from is not connected, its connections leave through the other one; if that server cannot reach the destination or has not allowed it, they fail until the first is connected again. The card names the server to run the command on.
- An IPv6 address goes in quotes, as the card shows it: `--allow '[fd00::10]:5432'`.
- To see what is open, or to close one:

```bash
sudo /usr/local/sbin/egress-agent-setup --list-allowed
```

```bash
sudo /usr/local/sbin/egress-agent-setup --disallow 192.168.0.224:1433
```

If the server says it does not know `--allow`, its agent is from before this feature: run the update command the organization's page shows for that server (see [Managing Your Own Server](#managing-your-own-server)), then run the command again.

### Good to know

- **Up to 16 destinations for a service**, one line for each port.
- **Connections are kept.** A connection that stays quiet is not closed, so a driver's connection pool works as it does today. When you take a destination off the list, the connections that are open to it are closed.
- **Keep your pools within the limits.** Each pod carries at most 100 connections to registered destinations at a time, all of them together. 25 of those places are kept for these connections alone, so HTTP requests that pile up never keep your application from its database; in return, a pod of a service that has destinations carries 25 fewer HTTP requests at a time, 125 in place of 150. All pods of a service together can hold 400 by default; the card shows the number for your service. These are counted apart from the service's HTTP requests: a connection pool never takes their place, and HTTP requests at their limit do not stop a pool from opening a connection. Replicas times pool size has to stay below it. All services of your organization together can hold 1,000 connections by default, HTTP requests and these connections alike, so the pools of every service count towards that total; the card shows your organization's number. If you need more, write to Komuta support.
- **SQL Server:** write the server with its port (`Server=name,1433`). A named instance (`SERVER\INSTANCE`) does not work, because finding its port needs UDP.
- **Not for systems that send the application on to other addresses:** MongoDB replica sets, Redis Cluster and Kafka. UDP is not carried.
- **Mail ports (25, 465, 587) are not carried.**
- **From a Komuta address, a port other than 80 and 443 needs Komuta's approval.** The address belongs to Komuta, so Komuta opens database and other TCP destinations on it for each organization on request. Until then such a destination cannot be added, and the card says so above the list. Write to Komuta support and name the server and port you need to reach. One that is already on the list stays there, marked **Not carried yet**: no connection to it gets through. Through your own server no approval is needed.
- **The port must not be one your application listens on itself.** The two cannot share a port inside the service. A service with no port of its own is deployed listening on port 80, so a destination on port 80 cannot be added to it.
- **Inside the service, a registered name leads to the exit on every port.** HTTP and HTTPS requests to that name leave from the fixed address too. A connection to a port of that name that you did not register is refused.
- **A destination you registered by IP address takes HTTP requests too.** Write the address or the name the card shows, with the port you registered; the request leaves from the fixed address.
- **A refused connection is explained in the service's logs:** the destination is not registered, or your own server has not allowed it. The line names the command to run.

---

## Which Server a Service Leaves From

When your organization has two servers of its own, every service leaves from the first one unless you choose otherwise. Each server leaves from its own address and reaches its own network, so choose the one whose address the other side allows, or the one on the same network as your database.

1. Open the service's **Static outbound IP** card.
2. Under **Which server this service leaves from**, choose **Your first server** or **Your second server**, and press **Save**.

Good to know:

- **Saving does not redeploy the service.** New connections leave from the chosen server within about a minute; connections that are already open stay where they are until they close.
- **While the chosen server is not connected**, the service's calls leave through the other one, from that server's address.
- **The switch cannot be turned on** for a service set to leave from your second server while that server is not connected.
- The choice is shown only while your organization leaves from its own servers and has two of them.

---

## Renewing the Proxy Password

Each service has its own password at the exit. If you think it leaked, press **Renew password** on the card. The service is redeployed with a new password. The old one keeps working until the time shown on the card, so no request is cut off. The password cannot be renewed again before that time.

To stop a leaked password without waiting for that time, press **End the old password** once the new version of the service has replaced every pod. The exit refuses the old password within about a minute, and nothing is redeployed. Requests of pods that still run with the old password fail, so do not press it while the redeploy is still going on.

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

- **If the server is not connected** and you have no second server, outgoing requests of the services that have their switch on are refused at the exit. They do not leave from another address, so the other side never sees an address it does not expect. With a [second server](#a-second-server), the requests leave from it until the first is connected again. If a server stays disconnected for more than a few minutes, Komuta sends a notification.
- **To update the agent**, look at the server's section on the page: it shows the agent version, and when that is not the current one, **Update the agent on this server** with an update command. Run the command on the server. It replaces the agent and keeps the server's settings; the connection drops for a few seconds.
- **To move to another machine**, create a new install command and run it there. It installs the agent with a new identity, and the old machine's connection stops working.
- **The agent is not a door into your server's internal network.** It refuses requests to private network addresses itself, except the destinations you opened on the server with `--allow`.
- **To detach the second server**, press **Disconnect this server for good** in its section. It cannot be detached while your services leave from it because the first is not connected, or while a service with its switch on is set to leave from it; set those services to your first server before. Afterwards nothing takes over while your first server is not connected.
- **To detach the first server**, first move to a Komuta address or turn the exit off, then press **Disconnect this server for good** on the page. To remove the agent from a server, run this on it:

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
| A database connection is refused | The destination is not registered on the service, or your own server has not allowed it | Check the list on the card; on your own server run the command the card shows. The service's logs say which of the two it is |
| A destination cannot be added because its port is not open from a Komuta address, or it is marked **Not carried yet** | The organization leaves from a Komuta address, where Komuta opens a port other than 80 and 443 for an organization on request | Write to Komuta support with the server and port; or connect your own server and choose **Use my own server**, which needs no approval |
| A private address cannot be added to the list | The organization leaves from a Komuta address, which cannot reach a private network | Connect a server on that network and choose **Use my own server** |
| A destination cannot be added because its port is in use | Your application listens on that port itself | Change the port your application listens on, or ask the other side for another port |
| The other side refuses requests now and then | Your services left from your second server for a while, and its address is not on the other side's allowlist | Have the second server's address allowlisted as well; the page shows it |
| The switch cannot be turned on: the second server is not connected | The service is set to leave from your second server, which is not connected right now | Check that the agent is running on that server, or set the service to leave from your first server |
| The second server cannot be disconnected | Your services leave from it right now, or a service is set to leave from it | Wait until the first server is connected again, and set those services to your first server |
| Requests fail with HTTP 503 from inside the service | All of the pod's outbound connections are busy | Close connections your application no longer uses, or add replicas; the card shows the limit for a pod |
| "Your own server" cannot be chosen | The server is not installed or not connected right now | Run the install command; if it is installed, check that the agent is running: `systemctl status egress-agent` |
| "Komuta stopped your organization's static outbound IP" | Komuta stopped the exit; nothing is charged while it is stopped | Write to Komuta support |
| "No Komuta address is free right now" | No address is ready to be given out. An address that is not ready is never given to you | Write to Komuta support; once a new address is opened you take it with the same button. The option to use your own server is not affected |
| "Not available for your organization" | The feature is not offered to your organization on this installation | Write to Komuta support |

---

## Stack and MCP

- **Stack:** writing `network.staticEgress: true` for a service, job or cron job makes the Stack turn that service's switch on; `false` turns it off. If you leave the field out, the console's setting is kept. The organization's choice of exit is not made in the manifest; it is made once in the console. Which calls use the fixed address, database and other TCP destinations, and the server a service leaves from are not written in the manifest either; they are kept on the service's card. Details: [Stack Manifest Reference](stack-manifest-reference.md).
- **MCP:** your assistant can read the state of the exit and, with your approval, change the exit, a service's switch, which calls use the fixed address, its database and other TCP destinations and the server it leaves from. It can also create the install command for your first or second server. It never runs the install, update or allow commands on your server; you do. Tools: [Komuta MCP](mcp-tools.md).

---

## Komuta Installed on Your Own Infrastructure

If you run Komuta on your own infrastructure, the feature comes with the same version. The administrator of your installation sets up the exit and turns it on; on an installation where it is not turned on, the page says "Not available for your organization".

---

## Related Documentation

- [Access & Ports](services-ports.md) — The page that holds the service's switch.
- [Environment Variables](services-environment-variables.md) — The page that shows the variable Komuta manages.
- [Billing](billing.md) — Statements and payment.
- [Bandwidth Plans](bandwidth-plans.md) — How fast a service can send data out.
