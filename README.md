Recon Table Styler — Excel Add-in

A one-click formatting and styling sidebar (Task Pane Add-in) for Microsoft Excel (Desktop & Web) designed specifically for reconciliation tables, financial sheets, and reports.

Live Demo: https://memair-here.github.io/recon-table-styler/

Features

6 Curated Color Schemes: Clean, distinct palettes with full-width 4-shade preview swatches (no clutter or duplicate shades):

Horizon of Skies (Blue)

Emerald Pine (Green)

Desert Amber (Orange)

Crimson Pulse (Red)

Velvet Orchid (Purple)

Obsidian Gold (Dark Slate & Gold)

Dynamic Conditional Formatting:

Error Highlighting: Automatically highlights Excel errors (#N/A, #VALUE!, #REF!, etc.) in soft red using =ISERROR(...).

Negative Difference Highlighting: Automatically highlights negative values in any column containing diff in amber.

Complete Table Styling:

Styled bold header row with vertical centering.

Clean zebra striping across data rows.

Thin continuous borders across the entire table.

Optional AutoFit column widths.

Readable, Compact UI: Stacked theme cards ensure full color scheme names are always visible—even inside narrow Excel sidebars.

Generic Live Style Preview: Preview your chosen theme and formatting rules safely using generic sample reconciliation data (Ref ID, Bank, Ledger, Difference, Channel) before applying them to Excel.

Clear Formatting: One-click button to remove formatting and conditional rules from your selection.

Dark & Light Mode: Built-in theme toggle for comfortable viewing.

How to Install in Excel

Option 1: Excel for the Web (Easiest)

Download or create recon_manifest.xml pointing to https://memair-here.github.io/recon-table-styler/.

Open Excel for the Web and open any workbook.

Go to Home / Insert → Add-ins → More Add-ins → MY ADD-INS.

Click Upload My Add-in and select recon_manifest.xml.

Option 2: Excel Desktop (Windows)

Save recon_manifest.xml inside a local folder (e.g., C:\ExcelAddins) and share that folder via Properties → Sharing.

In Excel, go to File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs.

Add the shared folder network path (e.g., \\YOUR-PC\ExcelAddins), check Show in Menu, and click OK.

Restart Excel, then go to Insert → My Add-ins → Shared Folder → Recon Table Styler.

How to Use

Select your table in Excel (make sure to include the Header row).

Choose one of the 6 color schemes from the sidebar.

Check or uncheck your preferred formatting options (#N/A errors, negative Difference, AutoFit).

Click Format Selected Recon Table.

Tech Stack

HTML5 & Vanilla JavaScript

Tailwind CSS

Office.js

GitHub Pages (Hosting)
