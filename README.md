# Awesome Pears 🍐 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> An un-official curated directory of GitHub projects building on the [Pear](https://pears.com) runtime and [Bare](https://github.com/holepunchto/bare) — the peer-to-peer application platform by [Holepunch](https://github.com/holepunchto).

**Pear** is an installable P2P runtime, development & deployment platform. Build, share, and extend unstoppable, zero-infrastructure apps for desktop, terminal, and mobile. **Bare** is the small, modular JavaScript runtime underneath it — designed for embedding and for running the same code on desktop and mobile.

📚 Official Resources
- [Pears.com](https://pears.com) - Official site.
- [Documentation](https://docs.pears.com/) - Guides, API reference, and module lists.
- [Showcases](https://pears.com/?section=showcases)
- [GitHub](https://github.com/holepunchto) - All official repositories.
- [News](https://pears.com/news/) - Official ecosystem news, including the [Pear Evolution](https://pears.com/news/pear-evolution/) announcement (Pear becoming an embeddable runtime library).
- [Keet.io](https://keet.io) - The flagship P2P app built on Pear.


## Contents

- [Community Projects and apps](#community-projects-and-apps)
- [Core Runtime](#core-runtime)
- [Building Blocks (Hyper* stack)](#building-blocks-hyper-stack)
- [Bare Modules](#bare-modules)
- [Native Embedding](#native-embedding)
- [Developer Tools & Utilities](#developer-tools--utilities)
- [Examples, Templates & Learning](#examples-templates--learning)

## Community Projects and apps

Projects from the wider ecosystem. Add yours via PR!

- [Holesail](https://github.com/holesail/holesail) - P2P network tunneling and reverse proxy software that supports both TCP and UDP protocols.
- [Kiwi](https://github.com/nexhero/Kiwi) - HTTP server built on the Bare runtime using the Holesail library.
- [PearDriveCLI](https://github.com/peardrive/PearDriveCLI) - CLI for PearDrive P2P file sync.
- [HiveRelay](https://github.com/bigdestiny2/P2P-Hiverelay) - Core3 blind relay infrastructure for Pear/Holepunch apps, packaged as Blindspark for home servers and operated as a live release-gated fleet.
- [pear-draw](https://github.com/stickyburn/pear-draw) - A fully P2P canvas, focused on UX.
- [pear-up](https://github.com/BobbyNooby/pear-up) - A simple P2P Omegle clone running on Pear (Talk to strangers)
- [pearpaste](https://github.com/bigdestiny2/pearpaste) - End-to-end encrypted note and clipboard sync over Pear/Holepunch.
- [swarmnero](https://github.com/grahamonero/swarmnero_pub) - P2P social site with XMR support built with Pear and Holepunch.
- [BareOS](https://bare-os.live/) - 
- [PearDoc](https://peardock.boats/) - PearDock is a peer-to-peer ops console for Docker on HyperDHT. Connect with a public key, then run containers, stacks, terminals, and tunnels over Noise-encrypted RPC.
- [PearDrop](https://github.com/peardrive/Peardrop) - Simple elegent P2P file sharing
- [PearBrowser](https://github.com/bigdestiny2/pearbrowser-desktop) - A local-first peer-to-peer browser, app store, search engine, naming layer, Nostr bridge, and site publisher for macOS, Windows, and Linux, built on the Pear Runtime.
- [PeerCord](https://git.churchofmalware.org/mastercodeon/Peercord) - A fully decentralized, peer-to-peer Discord clone powered by Pear Runtime and Hyperswarm.
- [Mirall](https://github.com/ok/mirall-app) - Secure large file transfer. No cloud. No middleman. 

### Not-actively developed
Recent commit older than 1 year

- [netpaste](https://github.com/holepunchto/netpaste) - Copy and paste over the DHT.
- [pear-radio](https://github.com/holepunchto/pear-radio) - Peer-to-peer music streamer.
- [hyperssh](https://github.com/holepunchto/hyperssh) - Run SSH over Hyperswarm.
- [hypershell](https://github.com/holepunchto/hypershell) - Spawn shells anywhere. Fully peer-to-peer, authenticated, and end-to-end encrypted.
- [hyperbeam](https://github.com/holepunchto/hyperbeam) - A 1-1 end-to-end encrypted internet pipe powered by Hyperswarm.
- [doodlepunch](https://github.com/lucvalsal/doodlepunch) - Multiplayer P2P drawing and guessing game made with Pear.

## Core Runtime

- [pear](https://github.com/holepunchto/pear) - Peer-to-Peer (P2P) Install & Deploy CLI. The Pear runtime itself.
- [bare](https://github.com/holepunchto/bare) - Small and modular JavaScript runtime for desktop and mobile.
- [bare-runtime](https://github.com/holepunchto/bare-runtime) - Prebuilt Bare binaries for macOS, iOS, Linux, Android, and Windows.
- [bare-kit](https://github.com/holepunchto/bare-kit) - Bare for native application development (iOS/Android).

## Building Blocks (Hyper* stack)

The P2P primitives Pear apps are made of.

### Data & Storage

- [hypercore](https://github.com/holepunchto/hypercore) - Secure, distributed append-only log. The foundation of the whole stack.
- [hyperbee](https://github.com/holepunchto/hyperbee) - An append-only B-tree (key/value database) running on a Hypercore.
- [hyperdrive](https://github.com/holepunchto/hyperdrive) - Secure, real-time distributed file system.
- [hyperblobs](https://github.com/holepunchto/hyperblobs) - A blob store for Hypercore.
- [autobase](https://github.com/holepunchto/autobase) - Write concise multiwriter data structures with Hypercore.
- [corestore](https://github.com/holepunchto/corestore) - Manage collections of Hypercores.
- [localdrive](https://github.com/holepunchto/localdrive) - File system API mirroring Hyperdrive, for local directories.
- [mirror-drive](https://github.com/holepunchto/mirror-drive) - Mirror a Hyperdrive or Localdrive into another one.
- [hypercore-storage](https://github.com/holepunchto/hypercore-storage) - RocksDB storage driver for Hypercore.

### Networking

- [hyperswarm](https://github.com/holepunchto/hyperswarm) - Distributed networking stack for connecting peers by topic.
- [hyperdht](https://github.com/holepunchto/hyperdht) - The DHT powering Hyperswarm, with hole punching built in.
- [dht-rpc](https://github.com/holepunchto/dht-rpc) - Make RPC calls over a Kademlia-based DHT.
- [rpc](https://github.com/holepunchto/rpc) - RPC over the Hyperswarm DHT.
- [libudx](https://github.com/holepunchto/libudx) - Reliable, multiplexed, congestion-controlled streams over UDP (C library).
- [udx-native](https://github.com/holepunchto/udx-native) - JavaScript bindings for libudx.
- [protomux](https://github.com/holepunchto/protomux) - Multiplex multiple message-oriented protocols over a stream.
- [hyperswarm-secret-stream](https://github.com/holepunchto/hyperswarm-secret-stream) - Secret stream backed by Noise and libsodium's secretstream.
- [hyperswarm-dht-relay](https://github.com/holepunchto/hyperswarm-dht-relay) - Relay the Hyperswarm DHT over other transports (e.g. into the browser).
- [hyperswarm-seeders](https://github.com/holepunchto/hyperswarm-seeders) - A seeders-only swarm.

### Crypto & Encoding

- [sodium-native](https://github.com/holepunchto/sodium-native) - Low-level bindings for libsodium.
- [sodium-universal](https://github.com/holepunchto/sodium-universal) - Universal libsodium wrapper for Node.js, Bare, and the browser.
- [hypercore-crypto](https://github.com/holepunchto/hypercore-crypto) - The crypto primitives used in Hypercore.
- [noise-handshake](https://github.com/holepunchto/noise-handshake) - Simple Noise handshake supporting generic handshake patterns.
- [keypear](https://github.com/holepunchto/keypear) - Keychain that derives deterministic Ed25519 keypairs and attestations.
- [keet-identity-key](https://github.com/holepunchto/keet-identity-key) - Hierarchical deterministic key pairs (used by Keet's identity system).
- [blind-pairing-core](https://github.com/holepunchto/blind-pairing-core) - Core module for managing pairing requests.
- [compact-encoding](https://github.com/holepunchto/compact-encoding) - Compact encoding schemes for small, fast parsers and serializers.
- [hyperschema](https://github.com/holepunchto/hyperschema) - Registries of declarative compact-encoding schemas.
- [index-encoder](https://github.com/holepunchto/index-encoder) - Encode multiple values into sorted keys.
- [b4a](https://github.com/holepunchto/b4a) - Bridging the gap between Buffers and typed arrays.

## Bare Modules

Node.js-style building blocks for the Bare runtime. Full list at [docs.pears.com](https://docs.pears.com/).

- [bare-node](https://github.com/holepunchto/bare-node) - Compatibility modules for Node.js builtins in Bare.
- [bare-fs](https://github.com/holepunchto/bare-fs) - Native file system operations.
- [bare-tcp](https://github.com/holepunchto/bare-tcp) - Native TCP sockets.
- [bare-fetch](https://github.com/holepunchto/bare-fetch) - WHATWG Fetch implementation.
- [bare-events](https://github.com/holepunchto/bare-events) - Event emitters.
- [bare-os](https://github.com/holepunchto/bare-os) - Operating system utilities.
- [bare-module](https://github.com/holepunchto/bare-module) - Module (CJS/ESM) support.
- [bare-worker](https://github.com/holepunchto/bare-worker) - Higher-level worker threads.
- [bare-repl](https://github.com/holepunchto/bare-repl) - Read-Evaluate-Print-Loop environment.

## Native Embedding

Low-level engines and glue for embedding JavaScript anywhere.

- [libjs](https://github.com/holepunchto/libjs) - Simple, ABI-stable C bindings to V8 built on libuv.
- [libqjs](https://github.com/holepunchto/libqjs) - ABI-compatible replacement for libjs built on QuickJS.
- [libjsc](https://github.com/holepunchto/libjsc) - ABI-compatible replacement for libjs built on JavaScriptCore.
- [libpearsync](https://github.com/holepunchto/libpearsync) - Simple message passing between a libuv thread and something else.
- [bare-android](https://github.com/holepunchto/bare-android) - Example of embedding Bare in an Android application.
- [bare-ios](https://github.com/holepunchto/bare-ios) - Example of embedding Bare in an iOS application.

## Developer Tools & Utilities

- [brittle](https://github.com/holepunchto/brittle) - Brittle TAP test framework.
- [drives](https://github.com/holepunchto/drives) - CLI to download, seed, and mirror a Hyperdrive or Localdrive.
- [simple-seeder](https://github.com/holepunchto/simple-seeder) - Dead simple seeder.
- [serve-drive](https://github.com/holepunchto/serve-drive) - HTTP server for Hyperdrive/Localdrive entries.
- [watch-drive](https://github.com/holepunchto/watch-drive) - Watch a Hyperdrive or Localdrive and get the diff.
- [localwatch](https://github.com/holepunchto/localwatch) - Watch a directory and get a diff of changes.
- [repl-swarm](https://github.com/holepunchto/repl-swarm) - Attach to a Node REPL using Hyperswarm.
- [hyperswarm-doctor](https://github.com/holepunchto/hyperswarm-doctor) - Debugging tool for the swarm.
- [slab-hunter](https://github.com/holepunchto/slab-hunter) - Hunt for Buffer slabs indicative of a memory leak.
- [mininet](https://github.com/holepunchto/mininet) - Spin up and interact with virtual networks using Mininet and Node.js.
- [git-remote-punch-transport](https://github.com/holepunchto/git-remote-punch-transport) - Git remote helper for Hyperswarm transport.

## Examples, Templates & Learning

- [pear-docs](https://github.com/holepunchto/pear-docs) - Source of the official Pear documentation.
- [examples](https://github.com/holepunchto/examples) - Examples of basic flows for modules in the Holepunch ecosystem.
- [pear-workshop](https://github.com/holepunchto/pear-workshop) - Official Pear workshop.
- [hello-pear-electron](https://github.com/holepunchto/hello-pear-electron) - Embedding the Pear runtime into an Electron desktop app with P2P updates.
- [pear-expo-hello-world](https://github.com/holepunchto/pear-expo-hello-world) - Pear + Expo (React Native) starter.
- [filesharing-react-app-example](https://github.com/holepunchto/filesharing-react-app-example) - File-sharing Pear app built with React.
- [examples-p2p-desktop](https://github.com/pearopen/examples-p2p-desktop) - Examples of P2P apps running in a desktop environment.
- [examples-p2p-cli](https://github.com/pearopen/examples-p2p-cli) - Examples of P2P apps running in the terminal.
- [pear-appling](https://github.com/holepunchto/pear-appling) - Template repository for creating Pear applings (native shells for Pear apps).


## Contributing

Contributions welcome! Please open a PR adding your project with a one-line description. Projects should be building on, or for, the Pear runtime, Bare, or the Hyper* stack.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
