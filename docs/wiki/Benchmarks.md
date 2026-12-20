# Benchmarks

Every number here is produced by the `benchmark` workflow in the repository, on a GitHub-hosted runner, against hev-socks5-tunnel, sing-box and tun2socks over the same SOCKS5 server.

## Machine

| property | value |
|---|---|
| runner image | ubuntu24 20261129.29.1 |
| cpu | AMD EPYC 9V74 80-Core Processor |
| cpu cores | 4 |
| memory | 15.6 GB |
| kernel | Linux 7.0.0-1020-azure |
| zig | 0.17.1 |
| date | 2026-12-20 |

## Method

Two network namespaces joined by a veth pair. Traffic enters the tunnel device (MTU 8500), leaves through the same SOCKS5 server (hev-socks5-server) for every engine, and reaches the servers in the second namespace. Engines are interleaved: each round starts every engine once and runs every scenario against it, so background noise spreads evenly. CPU comes from `/proc/<pid>/stat` and memory from `VmRSS`, summed over all processes of an engine.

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

| engine | scenario | median | cpu % | max rss MB | rss after idle MB |
|---|---|---:|---:|---:|---:|
| zeptun-userspace | tcp-up-1 | 24.442 Gbit/s | 92 | 3.1 | 1.7 |
| zeptun-userspace | tcp-up-10 | 30.035 Gbit/s | 141 | 10.1 | 2.7 |
| zeptun-userspace | tcp-down-1 | 14.616 Gbit/s | 100 | 2.9 | 2.7 |
| zeptun-userspace | tcp-down-10 | 28.653 Gbit/s | 184 | 6.3 | 2.8 |
| zeptun-userspace | rr | 14614 tps p50=66us p99=90us p99.9=340us  | 37 | 2.9 | 2.8 |
| zeptun-userspace | rr-8x1k | 50276 tps p50=152us p99=296us p99.9=1376us  | 93 | 3.0 | 2.9 |
| zeptun-userspace | crr | 2823 tps p50=340us p99=396us p99.9=744us  | 44 | 4.8 | 4.7 |
| zeptun-userspace | udp-100k | 99982 echo pps (100.0% of 99992 sent)  | 46 | 5.4 | 4.7 |
| zeptun-userspace | udp-gso-100k | 99974 echo pps (100.0% of 99988 sent)  | 30 | 5.5 | 4.6 |
| hev | tcp-up-1 | 15.276 Gbit/s | 96 | 8.8 | 8.6 |
| hev | tcp-up-10 | 26.184 Gbit/s | 184 | 10.5 | 8.8 |
| hev | tcp-down-1 | 14.830 Gbit/s | 100 | 8.9 | 8.8 |
| hev | tcp-down-10 | 29.565 Gbit/s | 204 | 9.5 | 8.8 |
| hev | rr | 13746 tps p50=71us p99=93us p99.9=110us  | 44 | 8.8 | 8.8 |
| hev | rr-8x1k | 44365 tps p50=168us p99=384us p99.9=512us  | 133 | 8.9 | 8.8 |
| hev | crr | 2463 tps p50=396us p99=456us p99.9=592us  | 61 | 8.8 | 8.8 |
| hev | udp-100k | 99978 echo pps (100.0% of 99992 sent)  | 57 | 9.0 | 9.0 |
| hev | udp-gso-100k | 99973 echo pps (100.0% of 99992 sent)  | 56 | 9.3 | 9.2 |
| zeptun-hybrid | tcp-up-1 | 15.516 Gbit/s | 100 | 2.3 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 26.468 Gbit/s | 190 | 3.8 | 2.9 |
| zeptun-hybrid | tcp-down-1 | 15.448 Gbit/s | 100 | 3.1 | 2.8 |
| zeptun-hybrid | tcp-down-10 | 29.519 Gbit/s | 222 | 3.9 | 2.9 |
| zeptun-hybrid | rr | 13002 tps p50=75us p99=98us p99.9=292us  | 46 | 3.0 | 2.7 |
| zeptun-hybrid | rr-8x1k | 44635 tps p50=156us p99=436us p99.9=560us  | 151 | 2.8 | 2.5 |
| zeptun-hybrid | crr | 2166 tps p50=448us p99=544us p99.9=920us  | 69 | 6.3 | 6.0 |
| zeptun-hybrid | udp-100k | 99976 echo pps (100.0% of 99992 sent)  | 56 | 6.7 | 6.2 |
| zeptun-hybrid | udp-gso-100k | 99973 echo pps (100.0% of 99988 sent)  | 29 | 6.7 | 6.4 |
| tun2socks | tcp-up-1 | 6.870 Gbit/s | 180 | 17.3 | 17.3 |
| tun2socks | tcp-up-10 | 10.293 Gbit/s | 272 | 35.0 | 34.0 |
| tun2socks | tcp-down-1 | 4.007 Gbit/s | 164 | 37.4 | 21.8 |
| tun2socks | tcp-down-10 | 7.957 Gbit/s | 265 | 134.9 | 134.9 |
| tun2socks | rr | 8615 tps p50=114us p99=144us p99.9=186us  | 72 | 147.9 | 147.9 |
| tun2socks | rr-8x1k | 28652 tps p50=260us p99=600us p99.9=1056us  | 157 | 148.5 | 22.2 |
| tun2socks | crr | 1644 tps p50=592us p99=752us p99.9=1808us  | 95 | 36.9 | 36.9 |
| tun2socks | udp-100k | 68473 echo pps (68.5% of 99980 sent)  | 216 | 33.6 | 32.0 |
| tun2socks | udp-gso-100k | 70711 echo pps (70.7% of 99980 sent)  | 225 | 32.4 | 31.9 |

zeptun: startup 3 ms, idle 1188 KB, 5 wakeups in 20 s | tcp 1000: 3104 KB (conns: 1000/1000 established, 0 failed, 2515 conn/s) | udp 1000: 2744 KB (udp flows: 1000/1000 answered, 11687 flows/s)
hev: startup 3 ms, idle 538 KB, 2 wakeups in 20 s | tcp 1000: 9129 KB (conns: 1000/1000 established, 0 failed, 2670 conn/s) | udp 1000: 8997 KB (udp flows: 1000/1000 answered, 10362 flows/s)
singbox-system: startup 40 ms, idle 54040 KB, 6 wakeups in 20 s | tcp 1000: 70175 KB (conns: 1000/1000 established, 0 failed, 1786 conn/s) | udp 1000: 64971 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 39 ms, idle 55732 KB, 126 wakeups in 20 s | tcp 1000: 90831 KB (conns: 1000/1000 established, 0 failed, 1637 conn/s) | udp 1000: 94379 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 4 ms, idle 11188 KB, 228 wakeups in 20 s | tcp 1000: 58700 KB (conns: 1000/1000 established, 0 failed, 1585 conn/s) | udp 1000: 114292 KB (udp flows: 1000/1000 answered, 6071 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
