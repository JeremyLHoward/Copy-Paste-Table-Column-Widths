# Copy-Paste Table Column Widths

Version 1.0.0

Copy column widths from one InDesign table and paste them onto another, within a document or across documents.

[Download latest release](https://github.com/JeremyLHoward/Copy-Paste-Table-Column-Widths/releases/latest) · [Project page](https://jeremylhoward.github.io/copy-paste-table-column-widths/)

## What it does

- Keep a floating palette open while copying and pasting table column widths.
- Copy all widths from a table, or copy only the columns covered by a selected column or cell range.
- Paste onto a table with the same number of columns, a matching range, or a selected column and the columns to its right.
- Transfer widths across documents with different measurement units; widths are stored in points.
- Save copied widths between sessions and undo each paste in one step.

## Installation

1. On the release page, expand **Assets** and download **copy-paste-table-column-widths.zip**.
2. Unzip the download. In InDesign, open **Window → Utilities → Scripts**.
3. Right-click **User** and choose **Reveal in Finder** or **Reveal in Explorer**.
4. Put `Copy-Paste Table Col Widths.jsxbin` in the Scripts Panel folder.

## How to use it

1. Run Copy-Paste Table Col Widths from the InDesign Scripts panel. The palette is titled Avatar Tools.
2. Click inside a source table cell to copy every column width, or select a column or cell range to copy part of the table.
3. Click Copy Col Widths.
4. Click inside the destination table to apply all widths, or select a destination column or matching cell range. You can switch documents while the palette remains open.
5. Click Paste Col Widths. A whole destination table must have the same number of columns. A single selected column starts the paste and fills columns to its right.
6. Review the result. Use Edit > Undo to reverse the paste if needed.

## Requirements

Adobe InDesign with ExtendScript support on macOS or Windows.

The release was encoded and its package verified. It has not been run in InDesign as part of this release preparation; compatibility with specific InDesign versions has not been verified.

## Selection and saved widths

A cursor in a cell, a single cell, a row, or a whole table uses every column. A selected text frame uses its first table. Select a column or a range of cells to work with part of a table. A range covering every column is treated as the whole table.

The palette is titled **Avatar Tools**. Copied widths are saved to `~/Documents/Avatar Column Width Clipboard.txt`. InDesign needs permission to write to your Documents folder. This file contains the saved widths in points and is reused between sessions. The tool does not use the system clipboard.

## License

[MIT License](LICENSE) · Copyright (c) 2026 Jeremy Howard.
