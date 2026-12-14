### Hi, I'm Treston.

I send bug fixes to widely used open-source C and C++ projects, and I build the tooling that checks them.

- **Upstream fixes.** 62 pull requests merged across 29 projects: flight controllers, an RTOS, a Ruby implementation, Linux system and storage tools, and network, parsing and numeric libraries. Most are defects in input handling and integer arithmetic, found with bounded model checking (CBMC), sanitizers and AI assistance.
- **[dawnr](https://github.com/trestoncuzzort/dawnr).** Research software for coding with language models and checking the generated programs against tests and seven formal verifiers (Dafny, Verus, SPARK, Frama-C, Lean 4, Rocq, F\*), with a separate CBMC gate for real C functions.
- **[shipm](https://github.com/trestoncuzzort/shipm).** Shows what a pull request changes in a C program's behaviour: for every changed function it runs the old and the new version on the same inputs, and CBMC either proves that they agree within stated bounds or finds an input where they differ. Each difference is replayed on compiled code under sanitizers before it is reported. Milestone 1 of 9 (the `shipm check` command for C) runs end to end; built in the open.
- **[tup](https://github.com/trestoncuzzort/tup).** Linux From Scratch for arm64 built by a driver instead of by hand, with a receipt for every step: 139 book pages, 96 hashed source tarballs, and a disk image that boots under UEFI.
- **[locallm](https://github.com/trestoncuzzort/locallm).** A transformer trainer that builds language models from random weights on local hardware: tokenizer, multi-GPU training with exact resume, KV-cache and int8 inference, and a research record registered before each experiment ran.

#### Merged upstream

| Project | Merged | Examples |
|---|---|---|
| [PX4 Autopilot](https://github.com/PX4/PX4-Autopilot/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 27 | [send buffer too small for a full signed MAVLink frame](https://github.com/PX4/PX4-Autopilot/pull/29164), [S.Bus output values below the scale offset](https://github.com/PX4/PX4-Autopilot/pull/29149), [ring buffer indices after deallocate](https://github.com/PX4/PX4-Autopilot/pull/29070) |
| [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 1 | [bitarray: overflow in region bounds checks](https://github.com/zephyrproject-rtos/zephyr/pull/123506) |
| [libuv](https://github.com/libuv/libuv/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 2 | [idna: reject truncated UTF-8 sequences](https://github.com/libuv/libuv/pull/5414), [linux: report every cpu model in `uv_cpu_info`](https://github.com/libuv/libuv/pull/5529) |
| [open62541](https://github.com/open62541/open62541/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 1 | [UA_DateTime_parse truncated the year to 16 bits](https://github.com/open62541/open62541/pull/8686) |
| [fwupd](https://github.com/fwupd/fwupd/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 1 | [kernel command line: skip repeated separators](https://github.com/fwupd/fwupd/pull/11580) |
| [Net-SNMP](https://github.com/net-snmp/net-snmp/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 1 | [port number truncated in netsnmp_parse_ep_str()](https://github.com/net-snmp/net-snmp/pull/1197) |
| [mruby](https://github.com/mruby/mruby/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 3 | [mrbc: output name for an input name that has no dot](https://github.com/mruby/mruby/pull/8026), [`Array#fill(nil)` raised ArgumentError](https://github.com/mruby/mruby/pull/8030), [sprintf `%.2s` cut a multi-byte character in two](https://github.com/mruby/mruby/pull/8031) |
| [c-ares](https://github.com/c-ares/c-ares/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 1 | [ares_getaddrinfo() looked service names up only as TCP](https://github.com/c-ares/c-ares/pull/1482) |
| [btrfs-progs](https://github.com/kdave/btrfs-progs/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 2 | [empty number arguments read as 0](https://github.com/kdave/btrfs-progs/pull/1239), [`fi defrag -czstd --nocomp` was not refused](https://github.com/kdave/btrfs-progs/pull/1242) |
| [OSTree](https://github.com/ostreedev/ostree/pull/3718), [nvme-cli](https://github.com/linux-nvme/nvme-cli/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged), [audit-userspace](https://github.com/linux-audit/audit-userspace/pull/576), [p11-kit](https://github.com/p11-glue/p11-kit/pull/812) | 5 | deployment index parsing in `ostree admin`, a crash in `nvme feat perf-characteristics`, `nvme format --block-size` for all namespaces formatting with the wrong block size, invalid `auditctl -F` values accepted, object IDs with the digit 8 refused in `.p11-kit` files |
| [keepalived](https://github.com/acassen/keepalived/pull/2782), [Kamailio](https://github.com/kamailio/kamailio/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) and [its tests](https://github.com/kamailio/kamailio-tests/pull/34), [lldpd](https://github.com/lldpd/lldpd/pulls?q=is%3Apr+author%3Atrestoncuzzort+is%3Amerged) | 6 | invalid vrrp_script weight, invalid ka_reply_codes value, an empty search string in `{s.replace}` hanging a worker, is_in_subnet() unit tests, sign of LLDP-MED coordinates between -1 and 1, out-of-range `tx-hold` and `max-neighbors` accepted by lldpcli |
| [Betaflight](https://github.com/betaflight/betaflight/pull/15979), [INAV](https://github.com/iNavFlight/inav/pull/12206) | 2 | uvarint encoding of the value 128 |
| [libcoap](https://github.com/obgm/libcoap/pull/2230) | 1 | reject a CoAP option delta above 65535 |
| Boost: [ICL](https://github.com/boostorg/icl/pull/60), [Integer](https://github.com/boostorg/integer/pull/40), [Random](https://github.com/boostorg/random/pull/169), [Algorithm](https://github.com/boostorg/algorithm/pull/135) | 4 | interval endpoint overflow, GCD remainder overflow at the minimum value, degenerate negative-binomial parameters |
| [msgpack-c](https://github.com/msgpack/msgpack-c/pull/1209), [json-c](https://github.com/json-c/json-c/pull/992), [nanopb](https://github.com/nanopb/nanopb/pull/1207), [picolibc](https://github.com/picolibc/picolibc/pull/1449), [uncrustify](https://github.com/uncrustify/uncrustify/pull/4802) | 5 | printing empty bin/ext objects, float default initializers in exponent form, call-operator template arguments |

[All merged pull requests](https://github.com/search?q=author%3Atrestoncuzzort+is%3Apr+is%3Amerged+-user%3Atrestoncuzzort+-repo%3AUrielSlays%2Fagentvault-mcp-bridge&type=pullrequests) · [open pull requests](https://github.com/search?q=author%3Atrestoncuzzort+is%3Apr+is%3Aopen+-user%3Atrestoncuzzort+-repo%3AUrielSlays%2Fagentvault-mcp-bridge&type=pullrequests)

#### Contact

[tuptech.org](https://tuptech.org)
