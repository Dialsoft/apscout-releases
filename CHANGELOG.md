# AP Scout – release notes

## Android 1.0.0 — 2026-12-06

First release of **AP Scout for Android** ([download](https://github.com/Dialsoft/apscout-releases/raw/main/APScout.apk)):

- **Now**: your connection with a health-colored border, signal history, the step-by-step check (Wi-Fi, IP, gateway, internet, DNS), findings with what to try, and drops grouped by access point.
- **Access points**: every AP heard, grouped by physical AP, with Wi-Fi generation, security, 802.11r/k/v, clients and channel load. **Find** (warmer / colder meter) and **Label**.
- **Channels**: 2.4 / 5 / 6 GHz graphs and who shares each channel.
- **Survey**: floor plans per floor, scale in feet, Walk mode, Voice / Handheld / Data / Basic goals, pass / fail, signal, best / second AP, which-AP and ping heatmaps.
- **Best practices**: the same audit as Windows, with UniFi and Meraki fix guides.
- **Ping**: gateway and internet delay, loss, jitter and call quality (MOS); DNS check.
- **Log** and site notes; sites that switch automatically.
- **Documents**: client report and site documentation as PDF (Android's Save as PDF), or shared as text.
- Read-only **UniFi / Meraki** controller connection; automatic updates.

Every AP Scout version and what changed in it, newest first. AP Scout checks for new versions by itself and shows these notes before it updates.

User manual: [dialsoft.com/ap-scout/manual](https://dialsoft.com/ap-scout/manual/) · [PDF](https://dialsoft.com/ap-scout/AP-Scout-Manual.pdf) · Explainer video: [dialsoft.com/ap-scout](https://dialsoft.com/ap-scout/#video)

## 2.4.1 – December 25, 2026
- **🧰 New installer** ([APScout-Setup.exe](https://github.com/Dialsoft/apscout-releases/raw/main/APScout-Setup.exe)): the animated Dialsoft setup used by all Dialsoft products. It installs AP Scout for everyone who uses the PC (Program Files\Dialsoft\AP Scout), adds it to the Start menu (Dialsoft group) and, if you like, the desktop, and lists it in Settings > Apps with an uninstaller. Your sites, labels, floor plans and logs stay unless you tick the box to delete them.
- **Installed copies update themselves through Setup:** AP Scout downloads the new Setup, checks its fingerprint, asks Windows for permission once, updates quietly and starts again. The portable APScout.exe still updates itself in place.
- Release notes now come with AP Scout (APScout.RLN in its folder, and What's new in Setup).

## 2.4.0 – November 3, 2026
- **🗂 Site documentation** (Tools menu) fills itself in from UniFi or Meraki and from what AP Scout hears over the air: networks with their VLANs, subnets and DHCP ranges; every SSID's settings; every access point with its model, IP, MAC, serial number, firmware, floor and the switch port it's plugged into; gateways and switches. Save it as a PDF, copy it as text, or add it to the client report.
- **📚 How-to guides** (Tools menu): step-by-step UniFi and Meraki fixes, each ending with “How to confirm it worked”. They also appear under each Best practices item.
- **Guest isolation test:** from the guest network, ping a business device to prove guests can't reach it.
- **🔄 Re-check** button on the Best practices tab reads the controller again and re-grades after you make a change.

## 2.3.1 – November 1, 2026
- Site tabs now have an **×** to remove a site you don't need (it asks first, and the site's connection log moves to Unsorted, so no history is lost).
- Hovering a site tab explains what a site is.

## 2.3.0 – November 1, 2026
- **New 📣 Share button:** tell someone about AP Scout by email (your mail app, Gmail or Outlook web), Facebook Messenger, WhatsApp, Microsoft Teams, a text message (Phone Link), a Facebook or LinkedIn post, or a QR code they scan with their phone. The message is editable and remembers your name.

## 2.2.2 – November 1, 2026
- The title-bar update button now shows the result: **✓ Up to date · v2.2.2**, **⬆ Update to x.y.z** or **⚠ Update check failed**. Click it any time to check again.
- AP Scout checks for updates a few seconds after it starts.

## 2.2.1 – November 1, 2026
- **New 🔄 Check for updates button** in the title bar: click it to check right now. It spins while checking, shows a green dot when a new version is ready, and its tooltip shows your version, what's new and when it last checked.

## 2.2.0 – November 1, 2026
- **Site survey:** set the floor-plan scale in feet, continuous Walk mode, and a survey goal (Voice, Tablets & scanners, Business data, Basic/guest) with a Pass / fail map.
- **New map layers:** Pass / fail, Backup AP (2nd strongest) and Ping to gateway.
- **Best practices tab:** checks channels, channel widths, the number of SSIDs, fast roaming (802.11r/k/v), security, PMF and look-alike networks, and, with UniFi or Meraki connected, transmit power, minimum data rates, guest isolation, firmware and offline APs. Each item explains why it matters and how to fix it.
- The **client report** adds survey results with pass/fail maps for every floor, plus the best-practice review.
- Fixed: a floor plan loaded on the 2nd or later floor no longer replaces the first floor's plan.

## 2.1.1 – November 1, 2026 (first public release)
- **Automatic updates:** AP Scout checks for new versions every 6 hours and offers to install them (each download is checked against its published SHA-256 checksum).
- **Full exit:** the ⏻ button, Settings › Exit AP Scout, or Ctrl+Q shut it down completely.
- SSIDs can be grouped by access point; a plain-English **Drops** card with a Clear button; a health-colored animated border on the connection card.
- The Wi-Fi driver's hardware ID is shown, to make finding the right driver easy.
