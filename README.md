# pcap-split

Cuts a large capture into one file per TCP/UDP flow. Useful when Wireshark takes minutes to open a 2 GB pcap and the interesting stream is one of thousands.

## Usage

```
pcap-split capture.pcap --out flows/
pcap-split capture.pcap --out flows/ --min-packets 20
pcap-split capture.pcap --list
```

## Output

```
flows/10.0.0.5_51422-93.184.216.34_443.pcap   1841 pkts   2.3 MB
flows/10.0.0.5_51423-1.1.1.1_53.pcap             96 pkts   0.1 MB
flows/_udp-broadcast.pcap                        12 pkts   4 KB
```

## Notes

- Flow key is the 5-tuple; UDP flows without a reply go to a `_udp-*` bucket.
- Original timestamps are preserved, so merged files still sort correctly.
- `--min-packets` drops short-lived flows (scans, retries).

## License

MIT
