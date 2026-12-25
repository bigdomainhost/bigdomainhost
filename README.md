## Bigdomainhost

We're a small Indian hosting company, founded in 2026. We sell KVM VPS, VDS and dedicated servers in two partner Tier III data centres inside India: Mumbai (BOM-1) and Delhi NCR (DEL-1). cPanel and WordPress hosting runs in Mumbai, and WHM reseller hosting runs in Germany. Users in the south are served from Mumbai, typically 28–40 ms from Bangalore. Our VPS and servers are only in India, so if most of your visitors are abroad we're probably not the right host for you.

Website: **[bigdomainhost.in](https://bigdomainhost.in/)**

This GitHub is where we put small tools and scripts we write for the servers we manage and think other people could use. Start with [vps-first-boot](https://github.com/bigdomainhost/vps-first-boot), a script we wrote to harden a fresh Ubuntu or Debian VPS on day one.

For quick reference, [linux-server-cheatsheets](https://github.com/bigdomainhost/linux-server-cheatsheets) has one-page cheat sheets for SSH, ports, SFTP, npm, HTTP and Chrome errors, and the first boot of a new VPS.

Two more that work with any provider: [vcpu-check](https://github.com/bigdomainhost/vcpu-check) shows what CPU your VPS really has and measures steal time, and [india-vps-price-index](https://github.com/bigdomainhost/india-vps-price-index) is a CC BY 4.0 dataset of Indian VPS and server prices, first term against renewal ([readable version](https://bigdomainhost.in/india-vps-server-price-index.html)).

### What we run

| Product | |
|---|---|
| Web & cPanel hosting | [cpanel-hosting](https://bigdomainhost.in/cpanel-hosting.html) |
| WordPress hosting | [wordpress-hosting](https://bigdomainhost.in/wordpress-hosting.html) |
| Reseller hosting (WHM) | [reseller-hosting](https://bigdomainhost.in/reseller-hosting.html) |
| KVM VPS, Mumbai and Delhi NCR | [vps-hosting](https://bigdomainhost.in/vps-hosting.html) |
| VDS (dedicated vCPU cores) | [vds-hosting](https://bigdomainhost.in/vds-hosting.html) |
| Dedicated servers | [dedicated-servers](https://bigdomainhost.in/dedicated-servers.html) |
| GPU servers | [gpu-server-hosting](https://bigdomainhost.in/gpu-server-hosting.html) |

Also [Tally on Cloud](https://bigdomainhost.in/tally-on-cloud.html), [Minecraft servers](https://bigdomainhost.in/minecraft-server-hosting.html) and [development work](https://bigdomainhost.in/development.html) on a written quote. Current prices for every plan are on the [pricing page](https://bigdomainhost.in/pricing.html); hosting renews at the rate you signed up on. Orders and the client area are at [cloud.bigdomainhost.com](https://cloud.bigdomainhost.com). Setup guides live in the [docs](https://bigdomainhost.in/docs.html).

### Guides we've written

**Getting started**
- [How to host a website in India, step by step](https://bigdomainhost.in/guide-how-to-host-a-website.html)
- [Domain vs hosting: how they work together](https://bigdomainhost.in/guide-domain-vs-hosting.html)
- [VPS full form: what a virtual private server is](https://bigdomainhost.in/guide-what-is-vps.html)
- [VPS vs shared hosting: which one do you actually need?](https://bigdomainhost.in/guide-vps-vs-shared-hosting.html)
- [What is cPanel, and do you need it?](https://bigdomainhost.in/guide-what-is-cpanel.html) · [What is WHM?](https://bigdomainhost.in/guide-what-is-whm.html)
- [What a web server does: Apache, Nginx and LiteSpeed](https://bigdomainhost.in/guide-what-is-web-server.html)
- [How the SSL/TLS handshake works](https://bigdomainhost.in/guide-ssl-tls-handshake.html)
- [वेब होस्टिंग क्या है? (Hindi)](https://bigdomainhost.in/guide-web-hosting-kya-hai.html) · [सर्वर क्या है?](https://bigdomainhost.in/guide-server-kya-hai.html) · [प्रोटोकॉल क्या है?](https://bigdomainhost.in/guide-protocol-kya-hai.html) · [प्रॉक्सी सर्वर क्या है?](https://bigdomainhost.in/guide-proxy-server-kya-hai.html) · [ई-कॉमर्स क्या है?](https://bigdomainhost.in/guide-ecommerce-kya-hai.html)

<details>
<summary><b>Running a Linux VPS</b></summary>

- [Set up and secure a new Ubuntu 24.04 VPS](https://bigdomainhost.in/guide-ubuntu-vps-initial-setup.html)
- [How to SSH into a server](https://bigdomainhost.in/guide-how-to-ssh-into-server.html) · [SSH keys](https://bigdomainhost.in/guide-ssh-keys.html) · [SSH tunnels](https://bigdomainhost.in/guide-ssh-tunnel.html) · [SFTP and SCP](https://bigdomainhost.in/guide-sftp-scp.html)
- [SSH "connection refused" on port 22](https://bigdomainhost.in/guide-ssh-connection-refused.html)
- [Point your domain at a VPS](https://bigdomainhost.in/guide-point-domain-to-vps.html)
- [How much RAM does a VPS need?](https://bigdomainhost.in/guide-how-much-ram-does-a-vps-need.html)
- [Cron jobs and why yours isn't running](https://bigdomainhost.in/guide-cron-jobs.html)
- [Deploy a Flask, Django or FastAPI app](https://bigdomainhost.in/guide-deploy-python-app-vps.html)
- [Install cPanel and WHM on a VPS](https://bigdomainhost.in/guide-install-cpanel-on-vps.html)
- [Find and fix slow MySQL queries](https://bigdomainhost.in/guide-fix-slow-mysql-queries.html)
- [Which Ubuntu version am I running?](https://bigdomainhost.in/guide-check-ubuntu-version.html)
</details>

<details>
<summary><b>Fixing website errors</b></summary>

- [403 Forbidden](https://bigdomainhost.in/guide-403-forbidden.html) · [500 Internal Server Error](https://bigdomainhost.in/guide-500-internal-server-error.html) · [502 Bad Gateway](https://bigdomainhost.in/guide-502-bad-gateway.html) · [504 Gateway Timeout](https://bigdomainhost.in/guide-504-gateway-timeout.html)
- [ERR_CONNECTION_REFUSED](https://bigdomainhost.in/guide-err-connection-refused.html) · [ERR_CONNECTION_RESET](https://bigdomainhost.in/guide-connection-reset.html) · [ERR_TOO_MANY_REDIRECTS](https://bigdomainhost.in/guide-err-too-many-redirects.html)
- [ERR_SSL_PROTOCOL_ERROR](https://bigdomainhost.in/guide-err-ssl-protocol-error.html) · [NET::ERR_CERT_DATE_INVALID](https://bigdomainhost.in/guide-net-err-cert-date-invalid.html) · [DNS_PROBE_FINISHED_NXDOMAIN](https://bigdomainhost.in/guide-dns-probe-finished-nxdomain.html)
- WordPress: [install it](https://bigdomainhost.in/guide-install-wordpress.html) · [database connection error](https://bigdomainhost.in/guide-error-establishing-database-connection.html) · [white screen of death](https://bigdomainhost.in/guide-wordpress-white-screen-of-death.html) · [plugin not working](https://bigdomainhost.in/guide-wordpress-plugin-not-working.html) · [speed for Indian visitors](https://bigdomainhost.in/guide-wordpress-speed-optimization-india.html)
</details>

<details>
<summary><b>Choosing and moving hosts</b></summary>

- [Comparing VPS hosting providers in India](https://bigdomainhost.in/guide-best-vps-hosting-india.html)
- [Best web hosting in India: cPanel, WordPress and reseller compared](https://bigdomainhost.in/guide-best-web-hosting-india.html)
- [Best dedicated servers in India](https://bigdomainhost.in/guide-best-dedicated-server-india.html)
- [What a server costs in India, in rupees](https://bigdomainhost.in/guide-server-cost-india.html)
- [Switch web hosts with zero downtime](https://bigdomainhost.in/guide-migrate-website-to-new-host.html)
- [Who hosts a website? Find out with dig, whois and RDAP](https://bigdomainhost.in/guide-who-hosts-a-website.html)
</details>

<details>
<summary><b>Tally and Minecraft</b></summary>

- [Tally remote access](https://bigdomainhost.in/guide-tally-remote-access.html) · [Tally on mobile](https://bigdomainhost.in/guide-tally-on-mobile.html) · [TallyPrime backup and restore](https://bigdomainhost.in/guide-tally-backup.html) · [Tally multi-user](https://bigdomainhost.in/guide-tally-multi-user.html)
- [How much RAM a Minecraft server needs](https://bigdomainhost.in/guide-minecraft-server-ram.html) · [Make a Minecraft Java server on a VPS](https://bigdomainhost.in/guide-make-minecraft-server.html)
</details>

### Support

Phone **+91 75994 50220** during IST working hours, or WhatsApp any time, or email support@bigdomainhost.com. Hindi or English, answered by the engineers, not a call centre.

For bugs in anything on this GitHub, open an issue on the repo instead. It's easier for everyone to follow there.
