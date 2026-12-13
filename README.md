<div align="center">

# Caledapt Reader

**A tiny native Rust web reader for AI agents and structured research.**

[![Stage](https://img.shields.io/badge/stage-Developer%20preview-f59e0b?style=for-the-badge)](#status)
[![Rust](https://img.shields.io/badge/engine-Native%20Rust-000000?style=for-the-badge&logo=rust)](#architecture)
[![MCP](https://img.shields.io/badge/agent-MCP-69FBD3?style=for-the-badge)](#architecture)
[![Web3](https://img.shields.io/badge/Web3-Read%20only-627EEA?style=for-the-badge&logo=ethereum)](#architecture)
[![Linux](https://img.shields.io/badge/Linux-Baseline%20verified-16a34a?style=for-the-badge&logo=linux&logoColor=white)](#verification)

[![Binary](https://img.shields.io/badge/baseline%20binary-2.06%20MiB-69FBD3?style=flat-square)](#verification)
[![RAM](https://img.shields.io/badge/navigation%20RSS-~4.1%20MB-69FBD3?style=flat-square)](#verification)
[![Reader smoke](https://img.shields.io/badge/native%20smoke-16%2F16-16a34a?style=flat-square)](#verification)
[![Proxy](https://img.shields.io/badge/proxy%20fixtures-9%2F9-16a34a?style=flat-square)](#verification)
[![Stars](https://img.shields.io/github/stars/BryanFiFife/CaledaptReader?style=flat-square)](https://github.com/BryanFiFife/CaledaptReader/stargazers)
[![Issues](https://img.shields.io/github/issues/BryanFiFife/CaledaptReader?style=flat-square)](https://github.com/BryanFiFife/CaledaptReader/issues)
[![Last commit](https://img.shields.io/github/last-commit/BryanFiFife/CaledaptReader?style=flat-square)](https://github.com/BryanFiFife/CaledaptReader/commits/main/)

[Caledapt](https://caledapt.com) · [Caledapt Browser](https://github.com/BryanFiFife/CaledaptBrowser) · [Roadmap](#roadmap)

</div>

## Status

**Experimental headless research tool.** Source import pending. The independently tested shared reader baseline is not a certification of this standalone split. No production or executable release is approved.

Caledapt Reader is intended for deterministic static HTML extraction, with no graphical renderer, browser JavaScript runtime or Playwright dependency.

## Architecture

- Structured text, links, headings, tables and form metadata.
- Native HTTPS/TLS with explicit, blocked-by-default network configuration.
- SOCKS5 and HTTP CONNECT; Tor routing supported with an independently configured proxy.
- Bounded MCP research tools and read-only EVM RPC.
- Linux Landlock/seccomp isolated parser path.
- IPFS gateway support is experimental; content integrity verification remains outstanding.

## Verification

Historical measurements from the shared native reader before separation: 2.06 MiB executable, approximately 4.1 MB navigation RSS, 16/16 native smoke checks, 9/9 proxy-wire fixtures and 24/24 MCP bridge checks. These do not measure the newly separated product. The reader is not a general-purpose browser, anonymity service or JavaScript engine.

## Roadmap

- [x] Verified shared static-reading baseline
- [ ] Rebuild and validate standalone package
- [ ] Verify independent profile isolation
- [ ] Harden broker/IPC boundary and IPFS integrity
- [ ] Independent security review
- [ ] Signed, reproducible release packages

No open-source license is asserted until the owner confirms the project's licensing terms.
