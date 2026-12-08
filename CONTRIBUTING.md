# Contributing to This XDF Repository (AI Generated)

Thanks for helping expand and improve these TunerPro definitions! Because XDF files directly map ECU memory addresses, accurate XML formatting and verified scaling are critical.

## How to Contribute

1. **Fork the repository** using the button in the top-right corner of GitHub.
2. **Create a new branch** for your changes (e.g., `add-rail-pressure-maps` or `fix-boost-scaling`).
3. **Edit the `.xdf` file** in TunerPro (or a text/XML editor) and save your changes.
4. **Commit and push** your branch to your fork.
5. **Open a Pull Request** against the `main` branch of this repository.

## Guidelines for XDF Edits

To keep the XML diff clean and avoid breaking existing setups, please follow these rules:

* **Preserve Base Offsets & Header Info:** Do not change the XDF header base offset, endianness, or global file size unless fixing a confirmed bug.
* **Verify Addresses & Scaling:** Double-check memory addresses, data sizes (8-bit, 16-bit, 32-bit), signed/unsigned flags, and conversion formulas against a known stock binary before submitting.
* **Keep Descriptions Clear:** Fill out the map title, units (e.g., `mg/stk`, `hPa`, `°C`, `%`), and a brief note in the description field explaining what the map or scalar controls.
* **Use Consistent Categories:** Place new tables, constants, and flags into existing categories whenever possible instead of creating duplicate folders.
* **Avoid Unintended XML Re-sorting:** TunerPro sometimes reorders XML tags across the entire file when saving. Before opening a Pull Request, review the GitHub diff to ensure only the maps you worked on were modified.

## What to Include in Your Pull Request

When submitting a Pull Request, please include:
* **Software / Calibration Version:** Which ECU binary or software ID (e.g., `O_72T9...` or Bosch SW number) you tested the changes against.
* **Summary of Changes:** A quick list of added, renamed, or corrected maps/scalars.
* **Source / Verification:** Note whether the parameters were verified via A2L/DAMOS cross-reference, disassembly, or live logging.

## Disclaimer

All definitions are community-contributed and provided **as-is** without warranty. Always verify map addresses and back up your stock ECU read before flashing any modified binary.

