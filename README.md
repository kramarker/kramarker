# Mark Antar

Computer Engineering + Applied Mathematics at the University of Illinois Urbana-Champaign (May 2028) · Business minor

I build performance-minded systems in C++, quantitative research tools in Python, and FPGA hardware in
SystemVerilog. Looking for Summer 2027 internships in software/systems, quant, data, AI/ML and embedded/FPGA.

**Portfolio:** [kramarker.github.io](https://kramarker.github.io): each project with what I built, how it was tested, and its limits.

## Featured work

### [Neon Invaders: FPGA arcade game](https://github.com/kramarker/neon-invaders-fpga) · SystemVerilog · C · MicroBlaze
ECE 385 final project on a Spartan-7 board. Game logic in C on a MicroBlaze soft processor; a custom SystemVerilog
renderer draws 640×480 HDMI at 60 Hz with no framebuffer, fed by 48 memory-mapped AXI4-Lite registers that update
atomically once per frame. 168 host-side logic checks, self-checking xsim testbenches, timing met at 100 MHz;
demonstrated on the board. (Case study; course source is not public.)

### [lob-engine](https://github.com/kramarker/lob-engine) · C++20
Limit order book matching engine with price-time priority, integer-tick prices, partial fills, cancels, and
market / IOC / FOK orders, plus an order-entry gateway: a validated text protocol with reject codes and a
write-ahead journal that rebuilds the book exactly on restart. 40 GoogleTest cases under ASan/UBSan in CI; Google
Benchmark throughput and a TSC-based per-operation latency harness, with cross-machine results and known limitations.

### [quant-trading-backtester](https://github.com/kramarker/quant-trading-backtester) · Python
Backtester for MA crossover, RSI and Bollinger strategies with next-day execution and transaction costs.
Walk-forward validation shows the re-tuned strategy roughly matches buy-and-hold on Sharpe while cutting drawdown,
and does not beat it on return. Cross-asset generalization study with a short paper; 28 pytest tests.

### [quant-risk-simulator](https://github.com/kramarker/quant-risk-simulator) · Python
Monte Carlo engine comparing one-year VaR, CVaR and drawdowns under Gaussian, Student-t, stressed-volatility and
SPY block-bootstrap return models (5,000 paths each). Finding: real-data resampling raises tail risk more than
fat-tailed i.i.d. returns do. 17 pytest tests.

### [chicago-bikeshare-sql](https://github.com/kramarker/chicago-bikeshare-sql) · SQL · Python
Pipeline that loads 5.7 M public Chicago bike-share trips (2024) and NOAA daily weather into a normalized SQLite
schema: row-level validation with every rejection logged, idempotent per-file transactions, and analysis queries
using joins, CTEs and window functions. Indexes are justified with `EXPLAIN QUERY PLAN` and before/after timings. 34 pytest tests.

## Tools

C++20 (CMake, GoogleTest, Google Benchmark) · Python (pandas, NumPy, matplotlib, pytest) · C · SystemVerilog
(Vivado, Vitis, xsim) · SQL / SQLite (basic) · Git, GitHub Actions · Linux · MATLAB (basic)

## Contact

[LinkedIn](https://www.linkedin.com/in/-markantar) · markantar30@gmail.com
