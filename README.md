# 5-wireshark
# Task 5 – Wireshark ICMP Capture

## Objective
Capture and analyze ICMP Echo Requests and Echo Replies using Wireshark.

## Targets

| Target | IP Address |
|---|---|
| Google | 142.251.106.100 |
| Gateway | 10.0.2.1 |
| Localhost | 127.0.0.1 |

## Packet Captures

Three separate PCAPNG files were created:

- google.pcapng
- gateway.pcapng
- localhost.pcapng

Each capture contains exactly 4 ICMP Echo Requests and 4 ICMP Echo Replies.

## Observations

- **Fastest response:** Localhost – 0.086 ms average.
- **Slowest response:** Google – 67.428 ms average.
- **Gateway response:** 0.647 ms average.
- **Packet loss:** 0% for all three targets.
- **Failed target:** None.

## Tools Used
- Kali Linux
- Wireshark
- Ping command

## Display Filter
`icmp`
