# TCP Client-Server & TCP/IP Encapsulation

Computer Networks course project (HIT). It has two parts:

1. **TCP/IP encapsulation:** application-layer messages from a CSV file are packed by hand into IPv4 + TCP packets, then captured and analyzed in **Wireshark**.
2. **Multi-client TCP server:** a Python client-server app that handles several clients at the same time, one thread per client.

## Part 1 – Encapsulation and Wireshark analysis

[`tcp_ip_encapsulation.ipynb`](tcp_ip_encapsulation.ipynb) reads [`chat_input.csv`](chat_input.csv), which holds a short simulated client-server chat (`msg_id, app_protocol, src_app, dst_app, message, timestamp`). For each row, it:

- builds the **IPv4 header** and the **TCP header** byte by byte with `struct`, including the checksums
- sends the packet over loopback, using raw sockets on Linux/macOS or **Scapy + Npcap** on Windows, where the OS blocks raw TCP sockets
- lets you try different TCP flags: SYN, PSH+ACK, ACK, FIN and RST

The capture shows the full encapsulation chain: the application payload inside a TCP segment, inside an IP packet.

![Wireshark capture of TCP packets with payload on loopback](docs/wireshark_capture.png)

Useful filter: `tcp && tcp.len > 0 && ip.addr == 127.0.0.1`

## Part 2 – Multi-client TCP server

| File | Role |
|---|---|
| [`server.py`](server.py) | Listens on `127.0.0.1:65432` and opens a new thread for each client. It tracks active connections with a shared counter protected by `threading.Lock`, sends a welcome message and echoes back every message. |
| [`client.py`](client.py) | Interactive client: connects, sends messages and prints the server's replies. Handles refused or dropped connections. |
| [`simulate_clients.py`](simulate_clients.py) | Load test: starts 5 clients in parallel threads to check that the server stays stable under concurrent connections. |

Built only with the Python standard library (`socket`, `threading`).

![Server output with several clients connected at once](docs/server_concurrent_clients.png)

## Run

```bash
# Part 2
python server.py            # terminal 1
python client.py            # terminal 2 (interactive)
python simulate_clients.py  # or: 5 concurrent clients

# Part 1
pip install pandas scapy    # scapy is needed on Windows only
jupyter lab tcp_ip_encapsulation.ipynb
```

On Windows, install Wireshark with Npcap, choose **"Support loopback traffic"** during installation, run Jupyter as Administrator, and capture on the **Adapter for loopback traffic capture**.
