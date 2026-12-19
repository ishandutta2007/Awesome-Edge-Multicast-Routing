# Awesome-Edge-Multicast-Routing

## Top Edge Multicast Routing Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Anycast & Multicast Routing, Low-Latency Live Media Fan-Out, WebRTC SFUs, SRT/RIST/HLS/DASH Edge Relay & IP Multicast-to-Unicast Bridges*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Multicast Routing & Live Stream Fan-Out**. These tools and network daemons enable single-ingest, massive-fan-out media and packet distribution—spanning BGP Anycast and PIM-SM/SSM IP multicast routing, QUIC/AMT (Automatic Multicast Tunneling) edge gateways, WebRTC Selective Forwarding Units (SFUs), SRT/RIST low-latency video relays, and globally distributed HLS/LL-HLS/DASH edge streaming servers.



**Examples** include Cloudflare Stream/Multicast, Livepeer, Wowza, Mux, Agora, Dolby.io (THEO/Millicast), AWS Elemental MediaLive, Akamai Media Delivery, Fastly, and Edgio/Limelight (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-concurrency live media fan-out servers (SRS, MediaMTX, OvenMediaEngine, MistServer), WebRTC SFUs (LiveKit, mediasoup, Janus), IP multicast/Anycast routing daemons (FRRouting, pimd, mcproxy), and SRT/RIST/FFmpeg edge transcoders — ideal for streaming architects, network engineers, CDN builders, and real-time media developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Stream & Magic Transit Anycast/Multicast](https://cloudflare.com)** | Global Anycast edge network and live video platform providing single-ingest WebRTC (WHIP/WHEP), RTMPS, and SRT distribution with adaptive bitrate encoding and global edge fan-out across 300+ cities. | $5.00/mo per 1,000 minutes stored + $1.00 per 1,000 minutes delivered | No standalone free tier; Pro ($20/mo) and Business plans include 100 minutes stored and 10,000 minutes delivered/mo |
| **[Livepeer Studio](https://livepeer.studio)** | Decentralized video infrastructure network and API platform distributing real-time transcoding and low-latency live stream routing across globally distributed GPU orchestrator nodes. | ~$0.0055/min for live ABR transcoding (~$0.0015/min storage, ~$0.0005/min delivery) | 1,000 free transcoding minutes/month (developer sandbox) |
| **[Wowza Video & Wowza Streaming Engine](https://wowza.com)** | Enterprise live streaming and edge media routing platform supporting WebRTC, SRT, RTMP, HLS, and multi-target CDN/multicast origin-edge syndication. | $99/mo (Wowza Video Growth) / $195/mo (Streaming Engine Basic) | 30-day free trial for both Wowza Video and Wowza Streaming Engine |
| **[Mux Video](https://mux.com)** | Developer-first live and on-demand video API platform offering instant global ingest, just-in-time packaging, Low-Latency HLS (LL-HLS), and real-time QoE telemetry. | $20/mo (Launch plan with $100 usage credit) or $0.0008/min delivery + $0.0024/min storage | 100,000 delivery minutes/mo, 10 stored on-demand video assets, 100,000 Mux Robots units/mo (no live streaming) |
| **[Agora](https://agora.io)** | Software-Defined Real-Time Network (SD-RTN) delivering ultra-low-latency global audio, video, and interactive live-broadcast fan-out to millions of concurrent viewers. | $0.99 per 1,000 audio minutes; $3.99 per 1,000 720p HD video minutes | 10,000 free combined RTC minutes/month (voice, video, and interactive live streaming) |
| **[Dolby.io / Millicast](https://dolby.com)** | Sub-second WebRTC real-time streaming CDN engineered for massive-scale interactive broadcasts, sports betting, and live production monitoring with multi-region edge cascading. | $495/mo (Standard tier with 500 GB CDN bandwidth) | 50 GB free data transfer/month (permanent free tier, no credit card required) |
| **[AWS Elemental MediaLive & MediaPackage](https://amazon.com)** | Broadcast-grade cloud video processing and just-in-time origin packaging service supporting CDI, SMPTE 2110, SRT, Zixi, and CloudFront global edge fan-out. | ~$0.50+/hr for single-pipeline HD encoding (~$0.01/hr idle channel fee) | No dedicated MediaLive free tier; general AWS Free Tier includes 100 GB/mo outbound internet data transfer |
| **[Akamai Media Delivery & Adaptive Media Delivery](https://akamai.com)** | Carrier-integrated global edge network delivering massive-scale live events, multicast-assisted ABR (mABR), and low-latency chunked-encoded streaming worldwide. | ~$0.03–$0.10/GB ($30–$100+/TB) via enterprise contract | No self-serve free tier; sales-assisted Proof of Concept (PoC) or 30-day / 15 TB trials on select Akamai products |
| **[Fastly Live Event Monitoring & Media Shield](https://fastly.com)** | Programmable edge cloud accelerating live HLS/DASH segments with request collapsing, origin shielding, and real-time edge purging across global PoPs. | $50/mo minimum spend (~$0.12/GB NA/EU bandwidth + $0.0075 per 10k requests) | $50 free trial credit upon signup (non-production testing, no credit card required) |
| **[Edgio (formerly Limelight Networks) Media Delivery](https://edg.io)** | High-capacity private global fiber backbone and edge caching network engineered for high-bitrate live broadcasts and large-scale media distribution. | ~$0.05–$0.06/GB (legacy 0–10 TB tier; wound down after Chapter 11) | No self-serve free tier; legacy sales-assisted enterprise Proof of Concept (PoC) only |



## Open-Source GitHub Projects



- **[SRS (Simple Realtime Server)](https://github.com)**  

  Flagship, high-efficiency open-source real-time video server written in C++ supporting origin-edge cluster cascading, RTMP, WebRTC (WHIP/WHEP), SRT, HLS, HTTP-FLV, and DVR.



- **[MediaMTX (formerly rtsp-simple-server)](https://github.com)**  

  Zero-dependency, single-binary open-source media router and proxy written in Go that reads, publishes, proxies, and converts live streams across SRT, WebRTC, RTSP, RTMP, LL-HLS, and UDP multicast.



- **[OvenMediaEngine](https://github.com)**  

  Sub-second latency open-source streaming server engineered in C++ with built-in origin-edge clustering, WebRTC, LL-HLS, SRT, and multi-bitrate transcoding.



- **[MistServer](https://github.com)**  

  Full-featured, next-generation open-source streaming media toolkit capable of ingesting and dynamically repackaging live streams into WebRTC, SRT, HLS, DASH, and TS multicast on the fly.



- **[LiveKit](https://github.com)**  

  Modern, scalable open-source WebRTC Selective Forwarding Unit (SFU) and real-time media mesh written in Go supporting multi-region node cascading, WHIP/WHEP ingest, and massive fan-out.



- **[mediasoup](https://github.com)**  

  Cutting-edge, ultra-fast C++ WebRTC SFU library with Node.js and Rust bindings supporting router-to-router piping (`pipeToRouter`) for multi-server edge fan-out topologies.



- **[Janus WebRTC Server](https://github.com)**  

  Modular, general-purpose open-source WebRTC server written in C featuring a dedicated Streaming plugin for broadcasting RTP/UDP multicast feeds to thousands of WebRTC viewers.



- **[Ant Media Server (Community Edition)](https://github.com)**  

  Open-source adaptive bitrate streaming engine supporting ultra-low-latency WebRTC, RTMP, HLS, and horizontal origin-edge clustering.



- **[Owncast](https://github.com)**  

  Self-hosted, single-binary open-source live video and web chat server built in Go offering S3/CDN edge offload and Fediverse compatibility.



- **[FRRouting (FRR - `pimd` & `pim6d`)](https://github.com)**  

  Industry-standard open-source IP routing protocol suite implementing PIM-SM (Protocol Independent Multicast - Sparse Mode), IGMPv3, MLDv2, and BGP Anycast for true network-layer multicast routing.



- **[pimd](https://github.com)**  

  Lightweight, standalone open-source PIM-SMv2 dynamic IP multicast routing daemon for Linux and BSD edge routers.



- **[smcroute](https://github.com)**  

  Static IPv4/IPv6 multicast routing daemon and CLI for Linux kernels enabling deterministic multicast forwarding across network interfaces and VPN/GRE tunnels without PIM overhead.



- **[mcproxy](https://github.com)**  

  High-performance open-source IGMP/MLD multicast proxy daemon for Linux supporting multiple upstream/downstream interfaces for edge multicast fan-out.



- **[udpxy](https://github.com)**  

  Ultra-lightweight open-source UDP-to-HTTP multicast-to-unicast relay daemon converting IPTV/MPEG-TS multicast streams into standard HTTP streams for edge clients.



- **[TVHeadend & MuMuDVB](https://github.com)**  

  Open-source DVB and IP multicast streaming tools for redistributing satellite, terrestrial, and UDP multicast transport streams across local and edge networks.



- **[SRT (Secure Reliable Transport - Haivision)](https://github.com)**  

  Open-source low-latency video transport protocol and C++ library optimizing live streaming performance across unpredictable, packet-loss-prone WAN/edge links with AES encryption.



- **[librist (Reliable Internet Stream Transport)](https://videolan.org)**  

  Open-source VideoLAN implementation of the RIST protocol supporting packet recovery, bonding, and multicast/unicast live contribution over unmanaged networks.



- **[NGINX-RTMP / `nginx-http-flv-module`](https://github.com)**  

  Battle-tested open-source NGINX media module enabling multi-tier RTMP/HTTP-FLV/HLS edge relay trees, GOP caching, and live stream pushing.



- **[FFmpeg](https://github.com)**  

  Universal open-source multimedia framework powering edge ingest transcoding, MPEG-TS UDP multicast muxing/demuxing, SRT/RIST relay, and LL-HLS packaging.



- **[GStreamer](https://github.com)**  

  Modular, pipeline-based open-source multimedia framework featuring native WebRTC, SRT, RIST, RTP/RTCP multicast, and hardware GPU transcoding elements.



### Additional Strong Open-Source Options



- **[Restreamer (datarhei)](https://github.com)** — Self-hosted open-source live video server with a sleek web UI built on FFmpeg for simultaneous multi-destination stream routing.

- **[Red5 Server (Open Source)](https://github.com)** — Open-source Java media server supporting RTMP, WebSockets, RTSP, and custom live stream routing plugins.

- **[mABR / ROUTE & FLUTE Open Tools (`mad-fcl` / `flute`)](https://github.com)** — Open-source implementations of IETF FLUTE/ALC protocols used in ATSC 3.0 and 5G Broadcast multicast-assisted adaptive bitrate (mABR) delivery.

- **[VLC / DVBlast (VideoLAN)](https://videolan.org)** — Simple, rock-solid open-source MPEG-2/H.264/HEVC transport stream demuxer and RTP/UDP multicast streaming application.
