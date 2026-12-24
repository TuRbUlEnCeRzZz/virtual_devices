# aquaero, firmware 2104

**Seen** on a real device on 2026-12-24, read with Coldplate's device collector 0.6.1 on Windows.
The serial number is replaced. Names are replaced by `Name1`, `Name2` and so on.
Bytes nobody can explain yet are zero. `changed` in `device.json` lists each place.

| File | What it holds |
|---|---|
| `device.json` | Model, firmware, report sizes, and what was replaced or left out |
| `usb-descriptors.bin`, `hid-report-descriptor-*.bin`, `string*.bin`, `bos.bin`, `msos20.bin` | What the device told the USB host |
| `feature-*.bin` | Its settings, names and other reports, as read |
| `status.jsonl` | 120 reports in 119 seconds: the first whole, then the bytes that changed |

Replaced or blanked: serial (4 bytes), unexplained (2098 bytes).
Not in this folder: hid-report-descriptor-0.bin (Windows does not give it out), hid-report-descriptor-1.bin (Windows does not give it out), original hid-report-descriptor-2.bin (Windows hides it, so the file is rebuilt from what Windows shows, with the right length), a steady feature 0x08 (two reads differed, the last one is kept), feature 0x08 (unexplained).

The collector only read. How the device reacts to writes is **open**.
