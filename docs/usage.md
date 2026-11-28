## Naming

`<src-ip>_<src-port>-<dst-ip>_<dst-port>.pcap`; UDP without reply goes to `_udp-<dst-port>.pcap`.

## Limits

Only classic pcap and pcapng with a single section are supported; nanosecond timestamps are preserved.
