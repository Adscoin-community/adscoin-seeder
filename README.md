# AdsCoin DNS seeder

Development fork of Dash seeder. Protocol identity follows the candidate Core network identities in https://github.com/Adscoin-community/adscoin/pull/1.

| Network | P2P port | Magic (wire order) |
|---|---:|---|
| Main | 28449 | a7 d3 91 e5 |
| Test | 28459 | a8 d3 91 e5 |

No inherited Dash DNS seeds or peer database are used. Supply at least one independent reachable peer by repeatable `--bootstrap <hostname-or-IP>`. The crawler resolves these names periodically at the default network port. Do not use the seed's own DNS hostname as its only bootstrap input. The initial minimum height is zero; a successful protocol handshake is not proof that a peer follows the correct chain. Production requires protocol compatibility testing, stronger chain identity checks, crawler hardening and monitoring.

## Build and run (Linux, pending verification)

    sudo apt install build-essential libboost-all-dev libssl-dev
    make -j"$(nproc)"
    ./dnsseed --help

After Core network activation and a reachable initial node are available:

    ./dnsseed -h seed.ads.rin.vc -n <authoritative-nameserver> -m <SOA-mailbox> --bootstrap <reachable-mainnet-peer> -p 5353 --simplelog

Replace angle-bracket placeholders with actual operator values. Run unprivileged in a dedicated working directory. Configure an authoritative DNS delegation and forward UDP port 53 to the service (TCP DNS support must be provided and tested by the DNS frontend). Do not expose a recursive resolver. Configure NS/glue as appropriate for the actual delegation. The testnet requires its own DNS zone and working directory; use `--testnet`. Main and test peer database filenames are distinct. Do not publish DNS records before the independent Core network and seeder interoperability are validated.

The proposed ports are not claimed as registered service ports. Build and live DNS verification have not been performed.
