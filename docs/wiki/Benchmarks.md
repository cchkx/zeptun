# Benchmarks

Every number here is produced by the `benchmark` workflow in the repository, on a GitHub-hosted runner, against hev-socks5-tunnel, sing-box and tun2socks over the same SOCKS5 server.

## Machine

| property | value |
|---|---|
| runner image | ubuntu24-arm64 20261213.212.1 |
| cpu |  |
| cpu cores | 4 |
| memory | 15.6 GB |
| arch | aarch64 |
| kernel | Linux 7.0.0-1020-azure |
| zig | 0.17.1 |
| date | 2026-12-21 |

## Method

Two network namespaces joined by a veth pair. Traffic enters the tunnel device (MTU 8500), leaves through the same SOCKS5 server (hev-socks5-server) for every engine, and reaches the servers in the second namespace. Engines are interleaved: each round starts every engine once and runs every scenario against it, so background noise spreads evenly. CPU comes from `/proc/<pid>/stat` and memory from `Pss` in `/proc/<pid>/smaps_rollup`, summed over all processes of an engine so shared pages count once.

Duration 8 s per scenario, 2 rounds, 4 queues. Memory is read twice: the highest sample while the scenario runs, and again after 5 s of idle, which shows whether an engine gives the memory back.

## Throughput

![throughput](res/throughput.svg)

## CPU

![cpu](res/cpu.svg)

## Request and response

![transactions](res/transactions.svg)

![latency](res/latency.svg)

## UDP

![udp](res/udp.svg)

## Memory

Memory is read twice per scenario: the highest sample while the load runs, and
again after a few seconds of idle. The second reading is what shows whether an
engine hands the memory back or keeps it for the life of the process.

![memory](res/memory.svg)

## Scenarios

| Scenario | What it measures |
|---|---|
| `tcp-up-1`, `tcp-up-10` | bulk upload over one and ten streams |
| `tcp-down-1`, `tcp-down-10` | the same downstream |
| `rr` | request and response on a held connection, one at a time |
| `rr-8x1k` | eight connections exchanging 1 KB messages |
| `crr` | connect, exchange, close, repeatedly |
| `udp-100k` | 100k datagrams per second, echoed |
| `udp-gso-100k` | the same with segmentation offload on the client |

## Raw results

| engine | scenario | median | cpu % | max pss MB | pss after idle MB |
|---|---|---:|---:|---:|---:|
| zeptun-userspace | tcp-up-1 | 23.900 Gbit/s | 98 | 2.9 | 1.6 |
| zeptun-userspace | tcp-up-10 | 32.288 Gbit/s | 141 | 9.9 | 2.6 |
| zeptun-userspace | tcp-down-1 | 20.602 Gbit/s | 99 | 2.8 | 2.6 |
| zeptun-userspace | tcp-down-10 | 26.171 Gbit/s | 195 | 6.1 | 2.7 |
| zeptun-userspace | rr | 10640 tps p50=90us p99=134us p99.9=164us  | 32 | 2.8 | 2.7 |
| zeptun-userspace | rr-8x1k | 39002 tps p50=194us p99=388us p99.9=512us  | 75 | 2.9 | 2.7 |
| zeptun-userspace | crr | 2010 tps p50=476us p99=600us p99.9=664us  | 34 | 3.6 | 3.6 |
| zeptun-userspace | udp-100k | 99976 echo pps (100.0% of 100000 sent)  | 35 | 4.2 | 3.6 |
| zeptun-userspace | udp-gso-100k | 99973 echo pps (100.0% of 99988 sent)  | 26 | 4.5 | 3.5 |
| hev | tcp-up-1 | 17.016 Gbit/s | 92 | 1.3 | 1.0 |
| hev | tcp-up-10 | 33.157 Gbit/s | 186 | 3.1 | 1.3 |
| hev | tcp-down-1 | 20.287 Gbit/s | 99 | 1.4 | 1.3 |
| hev | tcp-down-10 | 28.055 Gbit/s | 223 | 2.0 | 1.3 |
| hev | rr | 9577 tps p50=112us p99=134us p99.9=170us  | 40 | 1.3 | 1.3 |
| hev | rr-8x1k | 34994 tps p50=220us p99=492us p99.9=648us  | 126 | 1.4 | 1.3 |
| hev | crr | 1719 tps p50=560us p99=664us p99.9=728us  | 62 | 1.4 | 1.3 |
| hev | udp-100k | 99985 echo pps (100.0% of 99996 sent)  | 46 | 1.5 | 1.5 |
| hev | udp-gso-100k | 99978 echo pps (100.0% of 99992 sent)  | 48 | 1.8 | 1.7 |
| zeptun-hybrid | tcp-up-1 | 16.185 Gbit/s | 100 | 2.1 | 1.9 |
| zeptun-hybrid | tcp-up-10 | 31.791 Gbit/s | 214 | 3.7 | 2.7 |
| zeptun-hybrid | tcp-down-1 | 18.836 Gbit/s | 100 | 3.0 | 2.5 |
| zeptun-hybrid | tcp-down-10 | 37.045 Gbit/s | 223 | 3.7 | 2.8 |
| zeptun-hybrid | rr | 9311 tps p50=112us p99=142us p99.9=176us  | 38 | 2.8 | 2.7 |
| zeptun-hybrid | rr-8x1k | 33898 tps p50=222us p99=492us p99.9=664us  | 145 | 2.7 | 2.5 |
| zeptun-hybrid | crr | 1530 tps p50=632us p99=792us p99.9=888us  | 64 | 5.4 | 5.1 |
| zeptun-hybrid | udp-100k | 99980 echo pps (100.0% of 100000 sent)  | 40 | 5.7 | 5.2 |
| zeptun-hybrid | udp-gso-100k | 99978 echo pps (100.0% of 99992 sent)  | 27 | 5.8 | 5.4 |
| tun2socks | tcp-up-1 | 4.820 Gbit/s | 183 | 17.0 | 16.6 |
| tun2socks | tcp-up-10 | 7.645 Gbit/s | 272 | 37.3 | 36.7 |
| tun2socks | tcp-down-1 | 3.401 Gbit/s | 160 | 39.2 | 19.9 |
| tun2socks | tcp-down-10 | 8.163 Gbit/s | 260 | 139.3 | 139.3 |
| tun2socks | rr | 5463 tps p50=178us p99=240us p99.9=272us  | 67 | 139.3 | 139.3 |
| tun2socks | rr-8x1k | 20271 tps p50=368us p99=808us p99.9=1232us  | 167 | 145.9 | 145.9 |
| tun2socks | crr | 1169 tps p50=832us p99=1008us p99.9=2784us  | 99 | 145.9 | 33.9 |
| tun2socks | udp-100k | 53183 echo pps (53.2% of 99992 sent)  | 212 | 34.7 | 32.3 |
| tun2socks | udp-gso-100k | 52398 echo pps (52.4% of 99984 sent)  | 213 | 31.6 | 30.8 |

zeptun: startup 3 ms, idle 1076 KB, 4 wakeups in 20 s | tcp 1000: 2980 KB (conns: 1000/1000 established, 0 failed, 1906 conn/s) | udp 1000: 2696 KB (udp flows: 1000/1000 answered, 8558 flows/s)
hev: startup 3 ms, idle 498 KB, 2 wakeups in 20 s | tcp 1000: 8986 KB (conns: 1000/1000 established, 0 failed, 1833 conn/s) | udp 1000: 8958 KB (udp flows: 1000/1000 answered, 13946 flows/s)
singbox-system: startup 48 ms, idle 52712 KB, 6 wakeups in 20 s | tcp 1000: 68491 KB (conns: 1000/1000 established, 0 failed, 1279 conn/s) | udp 1000: 62951 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 48 ms, idle 54844 KB, 126 wakeups in 20 s | tcp 1000: 89343 KB (conns: 1000/1000 established, 0 failed, 1009 conn/s) | udp 1000: 92043 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 4 ms, idle 10548 KB, 220 wakeups in 20 s | tcp 1000: 57940 KB (conns: 1000/1000 established, 0 failed, 1040 conn/s) | udp 1000: 113788 KB (udp flows: 1000/1000 answered, 6153 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
