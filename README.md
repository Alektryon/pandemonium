# PANDEMONIUM.EXE

**A Sarkonian mesh-tag calculator and interactive guide to the CCRU Numogram.**

Select any combination of the ten Zones to see its mesh-tag, binary code, and corresponding entity. The Sigil, Numogram, and Matrix show the same selection from three angles.

Despite the name, PANDEMONIUM.EXE runs in a browser. Download [Pandemonium.html](./Pandemonium.html) and open it locally. The code, fonts, and reference data are embedded in that one file. It works offline without installation.

## Try it with three Zones

Press **7**, **3**, and **1**. The sigil draws a triangle, and the calculator identifies the Impulse-Entity `7:3:1` with mesh-tag **`0137`**.

Each side of the triangle is a Demon. Select a side to read its entry, or choose **Inspect 3 Demons** to see them together.

| Net-span | Demon | Mesh number |
| --- | --- | --- |
| `7::3` | Pabbakis | `#24` |
| `7::1` | Bubbamu | `#22` |
| `3::1` | Ixigool | `#04` |

Use **Undo** to return to the triangle. Press **M** to replace each Zone with its Syzygy partner, the digit that completes the sum to nine. The triangle rotates half a turn to `8:6:2`, mesh-tag **`0323`**. Press **M** again to return.

## Reading a mesh-tag

The binary positions run from Zone 9 on the left to Zone 0 on the right. Each active Zone contributes a power of two to the **order-number**. Subtract one from the order-number and write the result with four digits to get the **mesh-tag**.

For `7:3:1`, the sum is 2⁷ + 2³ + 2¹ = 138. The order-number is therefore `#138`, and the mesh-tag is `0137`.

| Entity | Selection | Binary | Order | Mesh-tag |
| --- | --- | --- | --- | --- |
| Tohu Bohu | None | `0000000000` | `#0` | Unassigned |
| Zone 0 | `0` | `0000000001` | `#1` | `0000` |
| Demon | `7::3` | `0010001000` | `#136` | `0135` |
| Impulse-Entity | `7:3:1` | `0010001010` | `#138` | `0137` |
| NOMO | `9:8:7:6:5:4:3:2:1:0` | `1111111111` | `#1023` | `1022` |

The ten switches give **1,024 possible states**. Only the empty state has no tag. A Demon's **mesh number** is its separate position in the 45-entry Pandemonium Matrix. The nine Demons whose net-spans include Zone 0 are also Doors.

## Three ways to explore

- **Sigil** places Syzygy partners opposite each other on a dial. Each bright chord joins a pair of selected Zones. With all ten Zones active, NOMO contains all 45 Demons.
- **Numogram** groups the five Syzygies by Pylon. Switch between **Currents** and **Gates** to trace their destinations. Select a path to load its source.
- **Matrix** arranges the 45 Demons by higher Zone (row) and lower Zone (column). Highlighted cells show the pairs in your selection. Corner marks identify Syzygies.

Use **Copy** to capture the reading as text, or **SVG** to save the current diagram as a scalable vector graphic.

## Search and shortcuts

Press **/** to open the Mesh index. Search by name, alias, title, description, or number. The queries `0137`, `#138`, `731`, `7:3:1`, and `0010001010` all find the same Impulse-Entity. To look up a Demon by its Matrix number, enter `Mesh #24`.

| Key | Action |
| --- | --- |
| `0`–`9` | Toggle a Zone |
| `M` | Mirror the selection through its Syzygies |
| `I` | Invert all ten switches |
| `Esc` | Close the current window or clear the selection |
| `/` | Open the Mesh index |
| `Enter` | Load the first search result |
| `?` | Open the field guide |
| `Ctrl` / `Cmd` + `Z` | Undo |
| `Ctrl` / `Cmd` + `Shift` + `Z` | Redo |

---

Vibe coded with [ChatGPT](https://chatgpt.com)
