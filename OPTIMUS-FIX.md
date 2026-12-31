# Optimus laptop fix (unofficial fork)

This fork of [Stambha](https://github.com/garvitsurana271/stambha) adds one fix for **hybrid-graphics (NVIDIA Optimus) laptops** whose NVIDIA GPU is refused at boot with `register BAR refused: Unassigned`. It is **not** an official Stambha build and the Stambha author has not reviewed it. It has been tested on **one** laptop (table below), so treat it as experimental. This branch is based on Stambha **0.6.7** (upstream `main`, 29 December 2026). The hardware test in the table was done on a build based on 0.6.5; the same code was rebased onto 0.6.7 without changes, and the rebase itself has not been run on hardware yet.

## Symptom

The boot log (`stambha log --output log.txt`) shows, for the NVIDIA GPU:

```
HOST PCI 0000:00:01.0 powered on through ACPI ... 0000:01:00.0 answers, 10de:25a2
GPU 0000:01:00.0 register BAR refused: Unassigned BAR0=Some(Memory { address: 0, size: 16777216, prefetchable: false, wide: false })
STAMBHA FATAL macOS cannot run without a GPU: no GPU started
```

The card answers on PCI, yet every BAR reads address 0.

## Cause

On these laptops the firmware assigns the GPU its BARs at POST and then powers the GPU's slot off (D3cold). Stambha powers the slot back on through ACPI before the PCI census. Removing a device's power resets its configuration space, so every BAR comes back as 0, and nothing writes the saved state back the way Linux's `pci_restore_state()` does. The GPU claim then refuses the unassigned register BAR.

The bridges above the GPU keep their memory windows, since only the slot's power was cycled, and the firmware's PCI map (taken while the GPU was on) still records where each BAR was.

## The fix

`crates/stela-boot/src/engine/gpu.rs`, in `claim()`:

- If the register BAR reads 0, `restore_plan()` pairs each memory BAR (in register order) with the next span of the firmware map for that function. A span must match the BAR's size exactly, be aligned to it, and sit below 4 GiB unless the BAR is 64-bit. Any other case returns `None` and nothing is written.
- `restore_bars_from_firmware()` then writes each BAR back with memory decoding off and reads them all back. If any BAR does not read back, every BAR is put back to 0 and the claim is refused exactly as before.
- It only runs where the claim is refused today, so a machine that already works is not affected.
- When it cannot restore, the log says why: the GPU's BARs as firmware left them, and the memory window of each bridge above the GPU.

Success looks like this in the log:

```
GPU 0000:01:00.0: its BARs written back where the firmware had them, decoding off: [...]
GPU USE ... draws macOS: NVIDIA GeForce RTX 3050 Mobile
```

## Tested hardware

| Laptop | GPUs | Result |
|---|---|---|
| Lenovo IdeaPad Gaming 3 15IAH7 (82S9), i5-12500H | RTX 3050 Mobile (GA107, 10de:25a2) + Intel Iris Xe, Optimus, no MUX | The RTX 3050 starts and draws macOS, which reaches the desktop. It is slow, as the translation layer is. |

**Might help:** laptops whose log matches the symptom above.
**Not expected to help:** machines with a MUX switch (use dGPU-only mode instead), Intel or AMD GPUs, or any other refusal reason. If your log shows something different, this fix does not apply.

## Using it

1. Download the Windows or Linux archive from this fork's **Releases** page.
2. Extract it and, with your Stambha stick plugged in, run `stambha update` (a stick made by Stambha or Stela keeps its macOS).
3. Boot the stick and check the log for the lines above.

Releases from this fork contain only the Windows and Linux tools. The workflow was changed to build the small macOS helper app on GitHub's Intel Mac runners, because the Apple-silicon runners were not available.

## Reporting results

Please open an issue on this fork with your laptop model, CPU, GPUs, the Stambha version, and the log lines that start with `GPU 0000:` (with any `--wifi-key` removed). A failed attempt is useful too: the log prints the GPU's BARs and the bridge windows.

## Credits and license

Stambha is by Garvit Surana and is based on Stela by Tyler Smith. This fork keeps the original licenses (see `LICENSE` and `LICENSES/`).
