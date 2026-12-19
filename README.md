<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge Multicast Routing Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Multicast-Routing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Multicast-Routing?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Edge Multicast Routing

> **Curated Directory of Edge Multicast Routing, Anycast CDNs, WebRTC SFUs, SRT/RIST Relays & Live Media Fan-Out Infrastructure (SaaS & Open-Source)**  
> *Last updated: December 2026*

This repository is a comprehensive, SEO-friendly guide to **Edge Multicast Routing**, **Low-Latency Live Video Fan-Out**, and **Real-Time Media Distribution**. It covers **BGP Anycast**, **PIM-SM/SSM IP multicast routing**, **QUIC/AMT (Automatic Multicast Tunneling)** edge gateways, **WebRTC Selective Forwarding Units (SFUs)**, **SRT/RIST low-latency video relays**, and **HLS/LL-HLS/DASH edge streaming servers**—ideal for streaming architects, network engineers, CDN builders, and real-time media developers.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Content Delivery Network (CDN)** market is valued at approximately **$29.3B–$36.9B in 2026**, while the broader **Live Video Streaming** market reaches **$134B–$139B in 2026**. The underlying edge infrastructure layer is **moderately to highly concentrated** around hyperscalers and major network providers (AWS, Cloudflare, Akamai), whereas the application, WebRTC, and specialized low-latency streaming layer remains **fragmented** with strong open-source and niche SaaS competition.

---

## ☁️ SaaS / Hosted Platforms

Sorted by **Company Size** (Market Cap / Valuation / Revenue, descending):

| Platform | Company Size (Valuation / Revenue) | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Elemental MediaLive & MediaPackage](https://amazon.com)** | ~$2.3T+ Market Cap (Amazon); $100B+ AWS ARR | Broadcast-grade cloud video processing and just-in-time origin packaging service supporting CDI, SMPTE 2110, SRT, Zixi, and CloudFront global edge fan-out. | ~$0.50+/hr for single-pipeline HD encoding (~$0.01/hr idle channel fee) | No dedicated MediaLive free tier; general AWS Free Tier includes 100 GB/mo outbound internet data transfer |
| **[Cloudflare Stream & Magic Transit Anycast/Multicast](https://cloudflare.com)** | ~$110B–$125B Market Cap; ~$2.73B TTM Revenue | Global Anycast edge network and live video platform providing single-ingest WebRTC (WHIP/WHEP), RTMPS, and SRT distribution with adaptive bitrate encoding and global edge fan-out across 300+ cities. | $5.00/mo per 1,000 minutes stored + $1.00 per 1,000 minutes delivered | No standalone free tier; Pro ($20/mo) and Business plans include 100 minutes stored and 10,000 minutes delivered/mo |
| **[Akamai Media Delivery & Adaptive Media Delivery](https://akamai.com)** | ~$15B–$16.5B Market Cap; ~$4.39B TTM Revenue | Carrier-integrated global edge network delivering massive-scale live events, multicast-assisted ABR (mABR), and low-latency chunked-encoded streaming worldwide. | ~$0.03–$0.10/GB ($30–$100+/TB) via enterprise contract | No self-serve free tier; sales-assisted Proof of Concept (PoC) or 30-day / 15 TB trials on select Akamai products |
| **[Dolby.io / Millicast](https://dolby.com)** | ~$7B+ Market Cap (Dolby Labs); ~$1.3B Annual Revenue | Sub-second WebRTC real-time streaming CDN engineered for massive-scale interactive broadcasts, sports betting, and live production monitoring with multi-region edge cascading. | $495/mo (Standard tier with 500 GB CDN bandwidth) | 50 GB free data transfer/month (permanent free tier, no credit card required) |
| **[Fastly Live Event Monitoring & Media Shield](https://fastly.com)** | ~$2.6B–$3.3B Market Cap; ~$719M TTM Revenue | Programmable edge cloud accelerating live HLS/DASH segments with request collapsing, origin shielding, and real-time edge purging across global PoPs. | $50/mo minimum spend (~$0.12/GB NA/EU bandwidth + $0.0075 per 10k requests) | $50 free trial credit upon signup (non-production testing, no credit card required) |
| **[Mux Video](https://mux.com)** | ~$1B Valuation; ~$45M–$50M ARR | Developer-first live and on-demand video API platform offering instant global ingest, just-in-time packaging, Low-Latency HLS (LL-HLS), and real-time QoE telemetry. | $20/mo (Launch plan with $100 usage credit) or $0.0008/min delivery + $0.0024/min storage | 100,000 delivery minutes/mo, 10 stored on-demand video assets, 100,000 Mux Robots units/mo (no live streaming) |
| **[Agora](https://agora.io)** | ~$290M–$365M Market Cap; ~$150M TTM Revenue | Software-Defined Real-Time Network (SD-RTN) delivering ultra-low-latency global audio, video, and interactive live-broadcast fan-out to millions of concurrent viewers. | $0.99 per 1,000 audio minutes; $3.99 per 1,000 720p HD video minutes | 10,000 free combined RTC minutes/month (voice, video, and interactive live streaming) |
| **[Livepeer Studio](https://livepeer.studio)** | ~$45M–$55M Token Market Cap; ~$0.6M–$2.8M Protocol Revenue | Decentralized video infrastructure network and API platform distributing real-time transcoding and low-latency live stream routing across globally distributed GPU orchestrator nodes. | ~$0.0055/min for live ABR transcoding (~$0.0015/min storage, ~$0.0005/min delivery) | 1,000 free transcoding minutes/month (developer sandbox) |
| **[Wowza Video & Wowza Streaming Engine](https://wowza.com)** | Private (Clearhaven Partners); ~$25M–$30M Est. Revenue | Enterprise live streaming and edge media routing platform supporting WebRTC, SRT, RTMP, HLS, and multi-target CDN/multicast origin-edge syndication. | $99/mo (Wowza Video Growth) / $195/mo (Streaming Engine Basic) | 30-day free trial for both Wowza Video and Wowza Streaming Engine |
| **[Edgio (formerly Limelight Networks) Media Delivery](https://edg.io)** | ~$300M–$370M Historical Revenue (Delisted / Chapter 11) | High-capacity private global fiber backbone and edge caching network engineered for high-bitrate live broadcasts and large-scale media distribution. | ~$0.05–$0.06/GB (legacy 0–10 TB tier; wound down after Chapter 11) | No self-serve free tier; legacy sales-assisted enterprise Proof of Concept (PoC) only |

---

## 🛠️ Open-Source GitHub Projects

Sorted by **GitHub_Stars** (descending):

- **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** [![GitHub_Stars](https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=social&color=white)](https://github.com/FFmpeg/FFmpeg/stargazers) — Universal open-source multimedia framework powering edge ingest transcoding, MPEG-TS UDP multicast muxing/demuxing, SRT/RIST relay, and LL-HLS packaging.
- **[SRS (Simple Realtime Server)](https://github.com/ossrs/srs)** [![GitHub_Stars](https://img.shields.io/github/stars/ossrs/srs?style=social&color=white)](https://github.com/ossrs/srs/stargazers) — Flagship, high-efficiency open-source real-time video server written in C++ supporting origin-edge cluster cascading, RTMP, WebRTC (WHIP/WHEP), SRT, HLS, HTTP-FLV, and DVR.
- **[Pion WebRTC](https://github.com/pion/webrtc)** [![GitHub_Stars](https://img.shields.io/github/stars/pion/webrtc?style=social&color=white)](https://github.com/pion/webrtc/stargazers) — Pure Go implementation of the WebRTC API widely used to build custom low-latency SFUs, edge relays, and multicast-to-WebRTC bridges.
- **[MediaMTX (formerly rtsp-simple-server)](https://github.com/bluenviron/mediamtx)** [![GitHub_Stars](https://img.shields.io/github/stars/bluenviron/mediamtx?style=social&color=white)](https://github.com/bluenviron/mediamtx/stargazers) — Zero-dependency, single-binary open-source media router and proxy written in Go that reads, publishes, proxies, and converts live streams across SRT, WebRTC, RTSP, RTMP, LL-HLS, and UDP multicast.
- **[NGINX-RTMP (`nginx-rtmp-module`)](https://github.com/arut/nginx-rtmp-module)** [![GitHub_Stars](https://img.shields.io/github/stars/arut/nginx-rtmp-module?style=social&color=white)](https://github.com/arut/nginx-rtmp-module/stargazers) — Battle-tested open-source NGINX media module enabling multi-tier RTMP/HTTP-FLV/HLS edge relay trees, GOP caching, and live stream pushing.
- **[LiveKit](https://github.com/livekit/livekit)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers) — Scalable, distributed WebRTC SFU written in Go with built-in multi-region edge mesh routing, WHIP/WHEP ingress, and massive-fan-out broadcasting.
- **[SRT (Secure Reliable Transport - Haivision)](https://github.com/Haivision/srt)** [![GitHub_Stars](https://img.shields.io/github/stars/Haivision/srt?style=social&color=white)](https://github.com/Haivision/srt/stargazers) — Open-source low-latency video transport protocol and C++ library optimizing live streaming performance across unpredictable, packet-loss-prone WAN/edge links with AES encryption.
- **[Centrifugo](https://github.com/centrifugal/centrifugo)** [![GitHub_Stars](https://img.shields.io/github/stars/centrifugal/centrifugo?style=social&color=white)](https://github.com/centrifugal/centrifugo/stargazers) — Scalable real-time messaging and pub/sub fan-out server supporting WebSocket, HTTP-streaming, SSE, and WebTransport for massive edge signaling.
- **[Janus WebRTC Server](https://github.com/meetecho/janus-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/meetecho/janus-gateway?style=social&color=white)](https://github.com/meetecho/janus-gateway/stargazers) — General-purpose, modular open-source WebRTC gateway in C supporting RTP/UDP multicast-to-WebRTC streaming, SFU video rooms, and edge cascading.
- **[mediasoup](https://github.com/versatica/mediasoup)** [![GitHub_Stars](https://img.shields.io/github/stars/versatica/mediasoup?style=social&color=white)](https://github.com/versatica/mediasoup/stargazers) — Cutting-edge WebRTC SFU written in C++ with Node.js/Rust bindings, supporting pipe transports for multi-server edge fan-out and ultra-low-latency broadcasting.
- **[Restreamer (datarhei)](https://github.com/datarhei/restreamer)** [![GitHub_Stars](https://img.shields.io/github/stars/datarhei/restreamer?style=social&color=white)](https://github.com/datarhei/restreamer/stargazers) — Self-hosted open-source live video server with a sleek web UI built on FFmpeg for simultaneous multi-destination stream routing.
- **[Ant Media Server (Community)](https://github.com/ant-media/Ant-Media-Server)** [![GitHub_Stars](https://img.shields.io/github/stars/ant-media/Ant-Media-Server?style=social&color=white)](https://github.com/ant-media/Ant-Media-Server/stargazers) — Real-time streaming engine supporting ultra-low-latency WebRTC, CMAF, HLS, RTMP, and SRT with adaptive bitrate edge delivery.
- **[FRRouting (FRR)](https://github.com/FRRouting/frr)** [![GitHub_Stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) — Industry-standard open-source IP routing protocol suite supporting BGP Anycast, PIM-SM/SSM, IGMPv2/v3, and MLD for carrier and edge multicast backbones.
- **[OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine)** [![GitHub_Stars](https://img.shields.io/github/stars/AirenSoft/OvenMediaEngine?style=social&color=white)](https://github.com/AirenSoft/OvenMediaEngine/stargazers) — Sub-second latency open-source streaming server engineered in C++ with built-in origin-edge clustering, WebRTC, LL-HLS, SRT, and multi-bitrate transcoding.
- **[GStreamer](https://github.com/GStreamer/gstreamer)** [![GitHub_Stars](https://img.shields.io/github/stars/GStreamer/gstreamer?style=social&color=white)](https://github.com/GStreamer/gstreamer/stargazers) — Modular, pipeline-based open-source multimedia framework featuring native WebRTC, SRT, RIST, RTP/RTCP multicast, and hardware GPU transcoding elements.
- **[TVHeadend](https://github.com/tvheadend/tvheadend)** [![GitHub_Stars](https://img.shields.io/github/stars/tvheadend/tvheadend?style=social&color=white)](https://github.com/tvheadend/tvheadend/stargazers) — Open-source TV streaming server and DVB/IP multicast redistribution tool for satellite, terrestrial, and UDP multicast transport streams.
- **[Red5 Server (Open Source)](https://github.com/Red5/red5-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Red5/red5-server?style=social&color=white)](https://github.com/Red5/red5-server/stargazers) — Open-source Java media server supporting RTMP, WebSockets, RTSP, and custom live stream routing plugins.
- **[MistServer](https://github.com/DDVTECH/mistserver)** [![GitHub_Stars](https://img.shields.io/github/stars/DDVTECH/mistserver?style=social&color=white)](https://github.com/DDVTECH/mistserver/stargazers) — Full-featured, ultra-lightweight C++ media server supporting SRT, WebRTC, RTMP, HLS, DASH, and automatic origin-edge load balancing.
- **[pimd](https://github.com/troglobit/pimd)** [![GitHub_Stars](https://img.shields.io/github/stars/troglobit/pimd?style=social&color=white)](https://github.com/troglobit/pimd/stargazers) — Lightweight standalone PIM-SM (Protocol Independent Multicast - Sparse Mode) routing daemon for Linux/BSD edge routers.
- **[mcproxy](https://github.com/mcproxy/mcproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/mcproxy/mcproxy?style=social&color=white)](https://github.com/mcproxy/mcproxy/stargazers) — High-performance open-source IGMP/MLD multicast proxy daemon for Linux supporting multiple upstream/downstream interfaces for edge multicast fan-out.
- **[udpxy](https://github.com/pcherenkov/udpxy)** [![GitHub_Stars](https://img.shields.io/github/stars/pcherenkov/udpxy?style=social&color=white)](https://github.com/pcherenkov/udpxy/stargazers) — Ultra-lightweight open-source UDP-to-HTTP multicast-to-unicast relay daemon converting IPTV/MPEG-TS multicast streams into standard HTTP streams for edge clients.
- **[librist (VideoLAN)](https://code.videolan.org/rist/librist)** — Open-source VideoLAN implementation of the RIST protocol supporting packet recovery, bonding, and multicast/unicast live contribution over unmanaged networks.
- **[VLC / DVBlast (VideoLAN)](https://code.videolan.org/videolan/dvblast)** — Simple, rock-solid open-source MPEG-2/H.264/HEVC transport stream demuxer and RTP/UDP multicast streaming application.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Multicast-Routing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Multicast-Routing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Multicast Routing**! 🙌

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools and benchmarks
- 📢 **Share** it with your networking, streaming, and DevOps communities

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
