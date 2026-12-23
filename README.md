Gridline Tools

3 fast, 100% local Manifest V3 browser extensions and 20 free, in-browser web tools.

Zero accounts. Zero tracking. Zero cloud uploads. No <all_urls> permissions.

Website: https://gridlinekit.com/
Free Browser Toolkit (20 Tools): https://gridlinekit.com/tools/
Privacy Policy: https://gridlinekit.com/privacy
Feedback & Bug Reports: Open an Issue in this repository or email support@gridlinekit.com
Free Local Browser Toolkit (20 Tools)

20 fast, zero-signup utilities for AI tables, Excel CSVs, text comparison, clean formatting, and JSON — running 100% locally in your browser.

Browse all 20 tools: https://gridlinekit.com/tools/
AI Table to Excel — Convert ChatGPT, Claude, or Gemini Markdown tables into Excel CSV (UTF-8 BOM) or Google Sheets TSV.
AI Text Cleaner — Strip hidden Unicode spaces, curly quotes, [1] citations, and stray Markdown from copied AI text.
PDF Table Fixer — Rebuild broken PDF tables that collapse into one vertical column when copy-pasted.
Excel to AI Markdown — Turn Excel, Sheets, or CSV cells into compact Markdown tables with live LLM token counts.
Multi-Keyword & Regex Highlighter — Highlight multiple keywords or regex patterns in distinct colors and copy matching lines.
Gridline Table Bookmarklet — Drag-and-drop HTML table exporter for locked-down work laptops where browser extensions cannot be installed.
Extensions
1. Clean Zap Print

Lightweight local alternative to Print Edit WE and heavy PrintFriendly editors. Click to remove ads, sidebars, and cookie banners before printing or saving a clean PDF.

Website & FAQ: https://gridlinekit.com/clean-zap-print
Chrome Web Store: https://chromewebstore.google.com/detail/clean-zap-print/jdjbgdfohdkgpplkffncbkopkpandhel
Microsoft Edge Add-ons: https://microsoftedge.microsoft.com/addons/detail/clean-zap-print/hkadobomlnkolachdnmcdpmblfkeabbm
Opera Add-ons: (Submitted — pending review)
Highlights (v1.2.1): Click-to-Zap, Keep Only This (full-width isolate print), Auto-Clean, Fix Page Breaks, Hide Images, No Backgrounds, Show Link URLs, Font Size (90/100/115%), Copy Clean Markdown, Undo (Ctrl+Z).
2. Multi-Term Highlighter

Fast "multiple Ctrl+F" highlighter built on the native CSS Custom Highlight API + StaticRange so it never mutates the page DOM or breaks clicks on React, LinkedIn, GitHub, or text inputs. Local free alternative to Multi Highlight and paid Highlighty.

Website & FAQ: https://gridlinekit.com/multi-term-highlighter
Chrome Web Store: https://chromewebstore.google.com/detail/multi-term-highlighter/anmgcggbbnhieobifmkljgbmejhjbldl
Microsoft Edge Add-ons: https://microsoftedge.microsoft.com/addons/detail/multi-term-highlighter/cmibficmigdffcjpmdgnphbopnodnjjc
Opera Add-ons: (Submitted — pending review)
Highlights (v1.2.1): Bulk keyword highlighting with live per-word counts, clickable color-coded scrollbar minimap, saved local presets, custom color per word, Regex (250 ms safety budget), Auto-Rescan, Alt+N / Alt+P navigation, Copy Matched Lines.
3. Grid Table Export

Free, local HTML & ARIA table exporter — no subscription paywall for CSV or Markdown (alternative to paid Table Capture plans).

Website & FAQ: https://gridlinekit.com/grid-table-export
Chrome Web Store: https://chromewebstore.google.com/detail/grid-table-export/efopmeichehacajodlkkkekjbahgffbf
Microsoft Edge Add-ons: (Submitted — pending review)
Opera Add-ons: (Submitted — pending review)
Highlights (v1.0.0): Download CSV (UTF-8 BOM for Excel), Copy for Excel / Google Sheets (TSV), Copy Markdown Table, Download JSON, merged cells (rowspan / colspan), auto-detect + Pick Table on Page, 4-row preview.
Permissions & Privacy

All three browser extensions follow the same strict minimal-permission architecture:

Permission	Why it is used
activeTab	Temporary access only to the tab you click the extension on
scripting	Injects the local script on demand when activated
storage	Saves local preferences, presets, and usage count on your device
Extensions: No <all_urls>, no background tracking, no remote code, no third-party analytics.
Web Tools (gridlinekit.com/tools/): All pasted text, tables, JSON, and local .csv files are processed 100% locally inside your browser tab — no user content is ever uploaded to any server.
Known Browser Limitations (Manifest V3)
Chromium blocks content scripts on internal pages (chrome://, edge://), extension stores, and the built-in native PDF viewer.
Cross-origin <iframe> elements and some closed Shadow DOM widgets cannot be modified by on-demand activeTab scripts.
Reporting a Bug

Open a new Issue for either a browser extension or a web tool and include:

Extension name & version or web tool name & URL (gridlinekit.com/tools/...)
Browser (Chrome, Edge, Opera, Firefox, etc.)
Public URL or sample input where the issue happened (if safe to share)
Short description of expected vs. actual behavior
