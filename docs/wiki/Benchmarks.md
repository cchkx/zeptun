# Benchmarks

Every number here is produced by the `benchmark` workflow in the repository, on a GitHub-hosted runner, against hev-socks5-tunnel, sing-box and tun2socks over the same SOCKS5 server.

## Machine

| property | value |
|---|---|
| runner image | ubuntu24 20261129.29.1 |
| cpu | AMD EPYC 7763 64-Core Processor |
| cpu cores | 4 |
| memory | 15.6 GB |
| kernel | Linux 7.0.0-1020-azure |
| zig | 0.17.1 |
| date | 2026-12-06 |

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
| zeptun-userspace | tcp-up-1 | 18.158 Gbit/s | 79 | 3.1 | 1.7 |
| zeptun-userspace | tcp-up-10 | 22.812 Gbit/s | 138 | 8.0 | 2.2 |
| zeptun-userspace | tcp-down-1 | 11.974 Gbit/s | 100 | 2.9 | 2.6 |
| zeptun-userspace | tcp-down-10 | 22.333 Gbit/s | 186 | 6.3 | 2.8 |
| zeptun-userspace | rr | 8976 tps p50=107us p99=148us p99.9=162us  | 37 | 2.9 | 2.8 |
| zeptun-userspace | rr-8x1k | 35638 tps p50=214us p99=436us p99.9=616us  | 108 | 3.0 | 2.8 |
| zeptun-userspace | crr | 2002 tps p50=480us p99=560us p99.9=664us  | 49 | 4.7 | 4.6 |
| zeptun-userspace | udp-100k | 99979 echo pps (100.0% of 99988 sent)  | 62 | 5.7 | 4.7 |
| zeptun-userspace | udp-gso-100k | 99975 echo pps (100.0% of 100000 sent)  | 41 | 6.6 | 4.6 |
| hev | tcp-up-1 | 11.613 Gbit/s | 96 | 1.4 | 1.2 |
| hev | tcp-up-10 | 19.823 Gbit/s | 191 | 3.0 | 1.4 |
| hev | tcp-down-1 | 12.464 Gbit/s | 99 | 1.4 | 1.4 |
| hev | tcp-down-10 | 22.654 Gbit/s | 210 | 2.1 | 1.4 |
| hev | rr | 8512 tps p50=113us p99=154us p99.9=166us  | 42 | 1.4 | 1.4 |
| hev | rr-8x1k | 36111 tps p50=204us p99=460us p99.9=672us  | 143 | 1.5 | 1.4 |
| hev | crr | 1847 tps p50=528us p99=592us p99.9=688us  | 64 | 1.4 | 1.4 |
| hev | udp-100k | 98527 echo pps (98.5% of 99992 sent)  | 73 | 1.7 | 1.7 |
| hev | udp-gso-100k | 99316 echo pps (99.3% of 99992 sent)  | 69 | 2.0 | 2.0 |
| zeptun-hybrid | tcp-up-1 | 11.913 Gbit/s | 100 | 2.3 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 20.785 Gbit/s | 180 | 3.8 | 2.8 |
| zeptun-hybrid | tcp-down-1 | 13.150 Gbit/s | 100 | 3.0 | 2.7 |
| zeptun-hybrid | tcp-down-10 | 23.577 Gbit/s | 216 | 3.8 | 2.9 |
| zeptun-hybrid | rr | 8334 tps p50=116us p99=158us p99.9=174us  | 42 | 3.0 | 2.8 |
| zeptun-hybrid | rr-8x1k | 30461 tps p50=254us p99=536us p99.9=736us  | 146 | 2.9 | 2.5 |
| zeptun-hybrid | crr | 1596 tps p50=608us p99=728us p99.9=800us  | 71 | 5.5 | 5.3 |
| zeptun-hybrid | udp-100k | 99907 echo pps (99.9% of 99992 sent)  | 74 | 6.3 | 5.5 |
| zeptun-hybrid | udp-gso-100k | 99985 echo pps (100.0% of 99996 sent)  | 42 | 6.1 | 5.6 |
| tun2socks | tcp-up-1 | 5.284 Gbit/s | 186 | 17.3 | 17.1 |
| tun2socks | tcp-up-10 | 7.731 Gbit/s | 265 | 37.5 | 37.2 |
| tun2socks | tcp-down-1 | 2.689 Gbit/s | 173 | 37.2 | 20.2 |
| tun2socks | tcp-down-10 | 6.184 Gbit/s | 270 | 129.0 | 129.0 |
| tun2socks | rr | 5296 tps p50=186us p99=228us p99.9=260us  | 70 | 129.2 | 129.2 |
| tun2socks | rr-8x1k | 19458 tps p50=388us p99=808us p99.9=1168us  | 175 | 141.1 | 141.1 |
| tun2socks | crr | 1242 tps p50=784us p99=944us p99.9=2144us  | 99 | 141.7 | 34.3 |
| tun2socks | udp-100k | 44439 echo pps (44.4% of 99988 sent)  | 223 | 42.1 | 34.6 |
| tun2socks | udp-gso-100k | 48042 echo pps (48.1% of 99980 sent)  | 235 | 35.0 | 32.7 |

zeptun: startup 5 ms, idle 1128 KB, 4 wakeups in 20 s | tcp 1000: 3112 KB (conns: 1000/1000 established, 0 failed, 1942 conn/s) | udp 1000: 2688 KB (udp flows: 1000/1000 answered, 9316 flows/s)
hev: startup 3 ms, idle 539 KB, 2 wakeups in 20 s | tcp 1000: 9126 KB (conns: 1000/1000 established, 0 failed, 2029 conn/s) | udp 1000: 8994 KB (udp flows: 1000/1000 answered, 7764 flows/s)
singbox-system: startup 50 ms, idle 53841 KB, 6 wakeups in 20 s | tcp 1000: 70132 KB (conns: 1000/1000 established, 0 failed, 1364 conn/s) | udp 1000: 64356 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 51 ms, idle 55989 KB, 126 wakeups in 20 s | tcp 1000: 95556 KB (conns: 1000/1000 established, 0 failed, 1271 conn/s) | udp 1000: 97388 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 5 ms, idle 11108 KB, 293 wakeups in 20 s | tcp 1000: 58604 KB (conns: 1000/1000 established, 0 failed, 1217 conn/s) | udp 1000: 114436 KB (udp flows: 1000/1000 answered, 4354 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
