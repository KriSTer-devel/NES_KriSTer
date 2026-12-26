# Nintendo Entertainment System (NES) for KriSTer (AMD Kria KV260)

KV260 port of **Nintendo Entertainment System (NES)** (`nes`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 256x240 @ 60.10 Hz, AXI_ERR=0
- **Test Media:** iNES cartridge ROM (.nes) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1460.417 MHz` (err `0.0078%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/NES_MiSTer](https://github.com/MiSTer-devel/NES_MiSTer)
- **Upstream Commit:** `ea777285778d`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_nes_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`nes.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/NES_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `ea777285778d`:
   ```bash
   git clone https://github.com/MiSTer-devel/NES_MiSTer.git NES_KriSTer/upstream
   git -C NES_KriSTer/upstream checkout ea777285778d
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/NES_KriSTer/upstream"
   vivado -mode batch -source NES_KriSTer/kv260/build_nes_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/nes.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/NES_MiSTer`.
