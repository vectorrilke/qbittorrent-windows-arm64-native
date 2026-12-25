# Privacy policy

Applies to the unofficial native Windows ARM64 builds of qBittorrent published in this repository (GitHub releases `v*-arm64` and the winget package `VectorRilke.qBittorrent-arm64`).

Last updated: December 25, 2026

## Summary

- These builds contain no telemetry, analytics, crash reporting or advertising. The maintainer of this repository receives no data from the application.
- qBittorrent is a peer-to-peer BitTorrent client. To work, it must share network information (such as your IP address) with other peers and with the trackers you use. This is how the BitTorrent protocol works, and it is controlled by you.
- Settings and data are stored only on your computer. You can delete them at any time.

The builds are compiled from the unmodified upstream qBittorrent source code ([qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)). This repository changes only the build process, not the application's behavior.

## What the application sends over the network

### BitTorrent activity (when you add and run torrents)

When a torrent is active, the application connects to other parties chosen by you or by the torrent:

- **Peers** (other BitTorrent users downloading or seeding the same torrent) can see your IP address, listening port, client name and version (for example `qBittorrent/5.3.2` and peer ID prefix `-qB`), which torrents you share with them (info hash), and which pieces you have.
- **Trackers** listed in the torrent or added by you receive your IP address, listening port, the torrent's info hash, the amount uploaded and downloaded, and your client name and version. Each tracker is run by a third party under its own privacy policy.
- **DHT** (Distributed Hash Table, on by default) publishes your IP address and port, and the info hashes of your torrents, to other DHT nodes.
- **Peer Exchange (PeX)** (on by default) shares addresses of peers you are connected to with other peers.
- **Local Peer Discovery (LSD)** (on by default) announces your torrents on your local network.
- **UPnP / NAT-PMP** (on by default) asks your router to open the listening port.
- **Web seeds and HTTP/HTTPS sources** in a torrent receive your IP address and the requested file ranges.

Torrent activity is public by nature. Anyone in the same swarm, and anyone monitoring it, can see your IP address and which torrents you share.

### Other connections

- **Update check** (on by default): at startup the application downloads `versions.json` from the official qBittorrent website (`www.qbittorrent.org` / `qbittorrent.github.io`) to see whether a newer upstream version exists. This sends your IP address and the client version to that website. Turn it off in *Tools > Options > Behavior > Check for program updates*. Note: the upstream update offer points to the official x64 builds, not to these ARM64 builds.
- **Peer country lookup** (off by default): if you turn on *Resolve peer countries*, the application downloads the free DB-IP country database from `download.db-ip.com`. The lookup itself happens on your computer.
- **Search plugins** (only if you install and use them): plugins are downloaded from the upstream `qbittorrent/search-plugins` repository on GitHub, and each search sends your query to the search sites of the plugins you enabled. Search requires Python, which is not included.
- **RSS feeds** (only if you add them): the application fetches the feeds you add, and their site icons, from the feed websites.
- **Tracker icons** (off by default): if turned on, the application downloads `favicon.ico` from tracker websites.
- **Web UI** (off by default): if you turn it on, the application runs a local web server that other devices can reach if your network allows it.

All of these go directly from your computer to the named service. None of them go through the maintainer of this repository.

## What is stored on your computer

The application stores its data in your Windows user profile:

- `%APPDATA%\qBittorrent\` - settings (`qBittorrent.ini` and related files).
- `%LOCALAPPDATA%\qBittorrent\` - torrent resume data (`BT_backup`), the list of your torrents, RSS data, logs, the peer country database and search plugins.

If a folder named `profile` exists next to `qbittorrent.exe`, the application uses portable mode and stores everything in that folder instead.

This data includes the torrents you have added, their save paths, your download and upload statistics, tracker and RSS addresses, and, if you entered them, proxy and Web UI credentials. It stays on your computer and is not sent anywhere, except as described above.

### Retention and deletion

- Data is kept until you delete it. Removing a torrent in the application deletes its resume data (and, if you choose, the downloaded files).
- Logs are rotated or deleted according to *Tools > Options > Behavior > Log file*.
- Uninstalling (for example `winget uninstall VectorRilke.qBittorrent-arm64`) removes the program but not your settings or data. To delete everything, close qBittorrent and delete the two folders listed above (or the `profile` folder in portable mode). Downloaded files are kept where you saved them.

## Your controls

In *Tools > Options*:

- **Connection > Proxy server**: send peer and tracker traffic through a proxy (for example SOCKS5) or use the application with a VPN, so peers and trackers do not see your own IP address.
- **BitTorrent > Privacy**: turn off DHT, PeX and Local Peer Discovery; turn on *Anonymous mode* (hides the client name and version from peers and trackers); require encryption.
- **Connection**: turn off UPnP / NAT-PMP port forwarding.
- **Behavior**: turn off *Check for program updates*.
- **Advanced**: keep *Resolve peer countries* and *Download tracker's favicon* turned off.

## Children

The application is not directed at children and does not knowingly collect information from anyone.

## Changes and contact

Changes to this policy are published in this file; the history is in the repository's commit log. Questions or concerns: open an issue at <https://github.com/vectorrilke/qbittorrent-windows-arm64-native/issues>.

Upstream qBittorrent is developed by the qBittorrent project, which is not affiliated with this repository.
