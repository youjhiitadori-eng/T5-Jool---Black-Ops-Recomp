# ZeroTier LAN play

This guide uses ZeroTier as a virtual network between players who are not on the same physical Wi-Fi. It does not embed the ZeroTier client or create a private network automatically: every player must install ZeroTier, join the same network, and be authorized by that network's administrator.

## What works in this source tree

- Zombies has a built-in **LAN > Host a LAN game / Find LAN games** flow. It discovers hosts by sending UDP broadcast queries to the game's LAN ports (3074–3079), then connects directly to the host.
- Multiplayer has a server browser and a **Direct Connect** path. Use the host's ZeroTier managed IPv4 address and the actual game server port.
- ZeroTier is a virtual network adapter. Game traffic still uses the game's normal UDP sockets; no ZeroTier SDK is required in the APK.

Automatic LAN discovery over ZeroTier depends on whether broadcast packets are forwarded by the ZeroTier network and Android VPN implementation. The current discovery code sends IPv4 broadcast; it does not enumerate ZeroTier interfaces or perform subnet-directed discovery. Therefore, if the host does not appear automatically, use Direct Connect where available. Do not assume the Wi-Fi LAN discovery list will always populate over ZeroTier.

## Setup

1. Install the official ZeroTier One app on every Android device (or the ZeroTier client on PC).
2. The network administrator creates a private ZeroTier network and shares its Network ID.
3. Each player joins that Network ID. The administrator must authorize every member in the ZeroTier Central console.
4. Wait until every device shows **ONLINE** and has a managed IPv4 address in the same ZeroTier network.
5. On the host, start the game mode:
   - Zombies: **Zombies → LAN → Host a LAN game**.
   - Multiplayer: host a match using the game's supported host flow.
6. On a joining device:
   - Zombies: open **Zombies → LAN → Find LAN games**. If the host is not discovered, the current Zombies LAN menu has no ZeroTier-IP entry field; use a supported direct-connect route only if exposed by that build.
   - Multiplayer: use **Direct Connect** and enter the host's ZeroTier managed IPv4 address plus the host's game port.
7. Keep the same game build/version on all players. For Zombies custom maps or mods, everyone must have compatible copies of the same map/mod.

## Network checks

- Allow the game's UDP traffic through the host firewall. The LAN discovery code probes UDP ports **3074–3079**; the actual game session uses the port selected by the host/game build.
- In ZeroTier Central, ensure the members are authorized and the network's flow rules permit peer-to-peer UDP traffic.
- Test with two devices first. Verify that each can ping/reach the other's managed IP using an appropriate network diagnostic, then test the game.
- Keep Android's ZeroTier VPN active while the game is running. Android may show a VPN/key icon.
- Do not expose the game port to the public internet just to use ZeroTier. Keep the ZeroTier network private and authorize only people you trust.

## Current limitations

This is a setup guide for the existing socket-based networking, not a claim that ZeroTier integration has been fully tested on every Android device. The repository currently has no embedded ZeroTier SDK, no in-app network-ID join/authorization flow, and no dedicated ZeroTier adapter discovery. In particular, Zombies LAN discovery currently relies on IPv4 broadcast and the Zombies LAN menu does not provide a manual ZeroTier-IP field. A future native implementation should add interface-aware unicast discovery and a manual host-IP field, then validate it on Android and Linux before marking ZeroTier support as fully tested.
