It is more convenient to build a combined Hex file and then flash it to the panel.

- open `panel.hex` with Notepad++ and save it as `panel_combined.hex`
- delete the last line: `00000001FF`
- open `panel_bl.hex` with Notepad++
- select all contents in the `panel_bl.hex` and then copy
- paste the binary code to the end of the `panel_combined.hex`
- save the file and the `panel_combined.hex` is ready.
