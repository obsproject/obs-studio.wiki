_**WHIP requires OBS Studio 30 or newer.**_

***

### Table of Contents:
* [General Overview](#general-overview)
* [Where can I use WHIP?](#where-can-i-use-whip)
  * [Services](#services)
  * [Encoders](#encoders)
  * [Servers](#servers)
  * [Libraries](#libraries)
* [How to use WHIP with OBS Studio](#how-to-use-whip-with-obs-studio)
* [Simulcast](#simulcast)

***

# General Overview
WHIP is a new protocol that enables broadcasting via WebRTC. WebRTC is a Free/IETF Standard for real-time communication.
WebRTC was originally used for conferencing, but is now common in security cameras, robots and other situations that need
sub-second latency and have dynamic conditions.

## Why WHIP?
* **Interactive latency** - Easier to interact with audience with only 100ms of delay.
* **Co-Hosting** - Add co-hosts from web browser or anywhere WebRTC is available.
* **P2P** - OBS can connect directly to a browser across networks, no servers needed.
* **E2E Encryption** - When configured servers can't access/modify video. No ad insertion.
* **Mobile Streaming** - WebRTC supports network switching. Move between Wifi/Cellular without disconnects.
* **Simpler Servers** - WebRTC handles publishing and playback. Less code to run when hosting servers.
* **Codec Flexibility** - AV1, H265 and Opus available. Custom codecs are possible.
* **More Platforms** - With WebRTC broadcast or watch from Web, Mobile, microcontrollers and more.
* **Multi-track** - Clients can send multiple feeds. Multi-lingual broadcasts or multiple video angles.

To learn more about WebRTC the protocol [WebRTC for the Curious](https://webrtcforthecurious.com/) is a Free/Open Source book
on how it works. The WHIP standard is [here](https://datatracker.ietf.org/doc/draft-ietf-wish-whip/).

***

# Where can I use WHIP?
## Services
* [Cloudflare](https://developers.cloudflare.com/stream/webrtc-beta/)
* [Dolby.io](https://dolby.io/solutions/real-time-streaming/)
* [Red5](https://www.red5.net/)
* [Tencent](https://www.tencentcloud.com/document/product/647/55633)
* [Twitch](https://www.twitch.tv/)
* [Broadcast Box](https://b.siobud.com)
* [Stage TEN](https://stageten.tv)

## Clients
* [BitWHIP](https://github.com/bitwhip/bitwhip) - WHIP publisher and player
* [Larix Broadcaster](https://softvelum.com/larix/)
* [GStreamer](https://gstreamer.freedesktop.org/documentation/webrtc/index.html?gi-language=c)
* [FFMpeg PR](https://github.com/ossrs/ffmpeg-webrtc)
* [whip-go](https://github.com/ggarber/whip-go)

## Servers
* [Broadcast Box](https://github.com/glimesh/broadcast-box)
* [Janus](https://github.com/meetecho/simple-whip-server)
* [LiveKit](https://github.com/livekit/livekit)
* [OvenMediaEngine](https://github.com/AirenSoft/OvenMediaEngine)
* [Simple Whip Server](https://github.com/meetecho/simple-whip-server)
* [SRS](https://github.com/ossrs/srs)
* [XIU](https://www.rustxiu.com/)

## Libraries
* [C#](https://github.com/sipsorcery-org/sipsorcery)
* [C++](https://github.com/paullouisageneau/libdatachannel)
* [C++](https://webrtc.googlesource.com/src/)
* [Elixir](https://github.com/elixir-webrtc)
* [Golang](https://github.com/pion/webrtc)
* [Javascript](https://github.com/medooze/whip-whep-js)
* [Microcontroller](https://github.com/sepfy/libpeer)
* [Mobile](https://github.com/software-mansion/react-native-whip-whep)
* [Python](https://github.com/aiortc/aiortc)
* [Rust](https://github.com/algesten/str0m)
* [Rust](https://github.com/webrtc-rs/webrtc)
* [Typescript](https://github.com/shinyoshiaki/werift-webrtc)

***

# How to use WHIP with OBS Studio

Obtain a URL and Bearer Token that you will use for your WHIP Session. A Bearer Token is just the WHIP name for 'Stream Key'.

Go to `Settings -> Stream` and set the following values.

Service: WHIP
Server: Server from WHIP Provider
Bearer Token: Bearer Token from WHIP Provider

Your settings page should look like this:

![](https://i.imgur.com/CmWfghR.png)

## Advanced Settings
If you want lower latency and higher quality you can tune your encoder settings. Go to `Settings -> Output` and set `Output Mode` to `Advanced.
This settings apply to all most codecs and encoders, but this example is specific to `x264`.

* **Keyframe Interval** - 1s
* **Profile** - Baseline
* **Tune** - zerolatency

Your settings page should look like this:

![](https://i.imgur.com/BrWFaF6.png)

***

# Simulcast
Simulcast allows OBS to send multiple quality levels of video. Simulcast is used for the following reasons.

* Generation Loss - Transcoding causes generational loss. Encoding once is higher quality.
* More control - Users control the exact encoding settings.
* Lower Latency - No trancode reduces latency.
* Simpler Servers - Transcoding is CPU intensive making it hard to manage.

OBS allows for between 1 and 4 layers to be sent. Each layers bitrate/resolution is
taken as a percentage of the global setting.

* **Total Layers 1**
  * 100% Resolution and Bitrate
* **Total Layers 2**
  * 100% Resolution and Bitrate
  * 50% Resolution and Bitrate
* **Total Layers 3**
  * 100% Resolution and Bitrate
  * 66% Resolution and Bitrate
  * 33% Resolution and Bitrate
* **Total Layers 4**
  * 100% Resolution and Bitrate
  * 75% Resolution and Bitrate
  * 50% Resolution and Bitrate
  * 25% Resolution and Bitrate

Simulcast is configured on the `Settings -> Stream` page. Below is a session that is configured to send 3 layers.

![](https://i.imgur.com/9OhJ8GN.png)