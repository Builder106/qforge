<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="docs/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.png">
  <img alt="QForge" src="docs/banner-dark.png">
</picture>

# QForge

[![CI](https://github.com/Builder106/qforge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Builder106/qforge/actions/workflows/ci.yml)

QForge contains a C neural-network library and tools for working with market data and orders. The library powers two finance examples. One generates returns from a model trained on simulated data, and the other trains an agent to buy, sell or hold. The repository also includes a market-by-order book, a packet capture parser and a pre-trade risk engine.

[Try the WebAssembly demos](https://qforge-neural.vercel.app)

<details>
<summary>Watch the examples run</summary>

![The trading example trains a deep Q-network and compares it with buy and hold](docs/demos/dqn.gif)

![The market generator trains on returns simulated by a GARCH model and reports statistics for generated returns](docs/demos/market_gen.gif)

</details>

## Run locally

Use Make and a C99 compiler such as GCC or Clang. The C++ order-book wrapper and its tests require a C++17 compiler.

```bash
make test
make dqn
make market_gen
```

| Command | What it runs |
| --- | --- |
| `make test_cpp` | C++ order-book tests |
| `make gradcheck` | Gradient checks against finite differences |
| `make bench` | Matrix and neural-network benchmarks |
| `make lob_bench` | Order-book throughput and latency benchmarks |
| `make pcap_bench` | Packet capture parsing and feed replay benchmarks |

## How the risk engine reserves collateral

Call `risk_reserve` before routing an order. A rejection leaves existing reservations intact. A fill releases the filled portion. Call `risk_release` for the remainder after a confirmed cancellation or rejection, a synchronous submit failure, or an unfilled IOC or FOK remainder.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/risk-reservation-dark.png">
  <img src="assets/diagrams/risk-reservation.png" alt="The reservation check either rejects the order or reserves collateral. A confirmed fill releases the filled portion. A release call frees the remaining reservation." width="780">
</picture>

[Diagram source](assets/diagrams/risk-reservation.html)

## Code and specifications

- [Neural-network examples](examples/) show training, prediction and gradient checking. The public C headers are in [include/](include/).
- [Level 3 order book](docs/specs/l3_order_book.md) describes how the book tracks individual orders.
- [Packet capture parser](docs/specs/pcap_parser.md) describes how the parser reads recorded exchange feeds.
- [Risk limit engine](docs/specs/risk_limit_engine.md) covers account limits, margin and reservation handling.

[Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)
