## Follow a request from browser to server

A browser asks for a catalog page. An application protocol such as HTTPS defines the exchange. Transport identifies the application endpoint using ports, and TCP can supply reliable, ordered delivery. IP addresses identify network endpoints for routing. Ethernet or Wi-Fi delivers frames across a local link. Each layer relies on the layer below and adds information needed for its part of the work.

## Use the models to isolate the symptom

The OSI model describes physical, data link, network, transport, session, presentation, and application layers. TCP/IP is commonly taught as four layers: link, internet, transport, and application. The mappings are approximate. When a staff workstation cannot reach a service, check the local link and address first, then name resolution, routing, and application responses. A working link light shows local connectivity. The browser can still fail because a DNS lookup or application request fails.

IPv4 uses 32-bit addresses. IPv6 uses 128-bit addresses and commonly represents them with colon-separated hexadecimal groups. A network prefix identifies a range of addresses. A router forwards packets between networks using destination information. Many environments run both protocol versions, so teams should account for both in management and firewall policy. TCP and UDP use ports, but IP addresses and ports answer different questions. An address helps locate an endpoint, and a transport port helps identify the service endpoint at that host.

## Understand the VPN boundary

A VPN uses a tunnel, often protected by encryption and peer authentication, to carry network traffic over another network. A site-to-site VPN can connect two branch networks. A remote access VPN can connect a user to permitted organization resources. Determine the endpoints and whether all traffic or only selected routes use the tunnel. A VPN protects traffic within its scope and still relies on trustworthy endpoints, correct routes, and authorization at the destination.

## Key points

- Each layer adds what it needs: **application** (HTTPS) → **transport** (ports; TCP for reliable ordered delivery) → **IP** (addresses, routing) → **link** (Ethernet or Wi-Fi frames).
- **OSI model (7 layers)**: physical, data link, network, transport, session, presentation, application.
- **TCP/IP model (4 layers)**: link, internet, transport, application. The mapping to OSI is approximate.
- Troubleshoot bottom-up: link and address → DNS name resolution → routing → application. A link light doesn't prove DNS or the app works.
- **IPv4** = 32-bit addresses. **IPv6** = 128-bit, written in colon-separated hex. Many networks run both, so firewall policy must cover both.
- A **network prefix** identifies an address range. **Routers** forward packets between networks.
- An **IP address** locates the host; a **port** (TCP/UDP) identifies the service on that host.
- **VPN** = a tunnel (usually encrypted and authenticated) over another network. **Site-to-site** links branches; **remote access** links a user.
- Check what a VPN covers (full or split tunnel). It still depends on trusted endpoints and authorization at the destination.

## References

- [Official ISC2 CC exam objectives](https://www.isc2.org/certifications/cc/cc-certification-exam-outline), accessed December 9, 2026.
