# mos-acia-6551

The MOS 6551 asynchronous communication interface adapter (ACIA), as a Rust
crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-acia-6551`](https://github.com/emu198x/mos-acia-6551/tree/main/crates/emu198x-mos-acia-6551) | [crates.io](https://crates.io/crates/emu198x-mos-acia-6551) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Dragon 64 uses it, and so does the Oric
Atmos's serial card.

## What it models

- **Registers:** four registers behind two register-select lines, with the
  hardware reset and programmed reset values.
- **Baud rate:** the on-chip generator, clocked from a 1.8432 MHz crystal.
- **Transmitter and receiver:** framed characters of 5 to 8 data bits, with
  optional parity and 1, 1.5 or 2 stop bits, and receiver echo mode.
- **Interrupts:** an open-drain `IRQ` output and the status bit that records
  an interrupt.
- **Modem lines:** the `CTS`, `DSR` and `DCD` inputs and the `DTR` and `RTS`
  outputs.

The chip exposes its state as public fields and is stepped by the machine on
the master clock. It owns no bus and makes no callbacks: the machine reads
and drives its pins between ticks.

The serial line is modelled one frame at a time, not as bit levels on a wire.
A host-side queue feeds bytes into the receiver, and a second collects the
bytes the transmitter finishes. Neither queue is part of a snapshot.

It models one 6551 and makes no distinction between silicon revisions. The
source cites the Synertek SY6551 datasheet and names the Dragon 64 ROM,
which was written for Rockwell's R6551. It does not say where the two differ
other than in the `DTR` case below. I have not checked whether any revision
behaves differently.

## Using it

```rust
use emu198x_mos_acia_6551::Acia6551;

let mut acia = Acia6551::new();
// Command register: DTR asserted, transmitter on. Control register: 1200
// baud from the internal generator, eight data bits, two stop bits.
acia.write(2, 0x0B);
acia.write(3, 0x98);
acia.write(0, b'A');
// Advance by crystal periods. One frame at 1200 baud is 11 * 16 * 96.
acia.advance(11 * 16 * 96);
let sent = acia.take_transmitted();
```

The [API documentation](https://docs.rs/emu198x-mos-acia-6551) is on docs.rs.

## How it is checked

The tests are in
[`src/lib.rs`](https://github.com/emu198x/mos-acia-6551/blob/main/crates/emu198x-mos-acia-6551/src/lib.rs).
The test module carries no header saying what each test is compared with, so
the sources below come from the crate documentation and the test names. "MAME"
means the `mos6551.cpp` device in MAME, which is an implementation, not a
measurement of hardware.

| Area | Checked against |
|---|---|
| Hardware reset values, control and command registers, stop-bit select | The Synertek SY6551 datasheet (test names cite it and its Figure 6) |
| Baud-rate divisors | The datasheet's rates; the divisors follow MAME |
| `CTS` gate on `TDRE`, interrupt-source bookkeeping, overrun | MAME |
| Transmitting with `DTR` off | The Dragon 64 ROM's behaviour, as the crate documentation describes it |
| Receiver, transmitter and modem-line interrupts, echo mode | No source named in the tests |

No test here compares the crate with a real 6551 or with the Dragon 64 ROM
running. The Dragon 64 ROM is described in the documentation, not exercised
by this repository.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-acia-6551),
where this chip's issues carry the `chip:mos-acia-6551` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **`DTR` and the transmitter.** Synertek's Figure 7 labels command bit 0
  "Disable Receiver/Transmitter". The Dragon 64 ROM transmits with that bit
  clear and never touches `DTR`, so a transmitter gated by `DTR` would stall
  after the first byte. Here `DTR` disables the receiver and every interrupt
  source, and the transmitter runs regardless. MAME gates both. This is the
  one place the crate follows the ROM over the datasheet text and over MAME.
- **The far end of the cable.** The peer is assumed to be set to the same baud
  rate and frame format as the ACIA, as a real terminal or printer must be.

## Not modelled

- **The external receiver clock.** Baud code 0 selects an external 16x clock
  input. It is not modelled, and the chip stops in both directions when it is
  selected.
- **Bit-level timing on the wire.** The serial line is modelled at frame
  level only.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the 6551 revision, include the
program or register sequence, and say what real hardware does and how you
know: a datasheet page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-acia-6551/blob/main/crates/emu198x-mos-acia-6551/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
