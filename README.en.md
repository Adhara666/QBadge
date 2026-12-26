<p align="center">
  <img src="docs/images/banner.png" alt="QBadge" width="100%">
</p>

<p align="center">
  <a href="README.md">简体中文</a> | English
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zotero-8%20%7C%209%20%7C%2010%20%7C%2011-CC2936" alt="Zotero 8-11">
  <img src="https://img.shields.io/badge/version-0.5.1-blue" alt="version 0.5.1">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey" alt="platform">
</p>

# QBadge

Show CAS journal quartiles, university journal tiers, JCR 2025 category quartiles, and 2025 Journal Impact Factors directly in Zotero's item list.

![QBadge item list](docs/images/overview.png)

## Features

- **Four independent columns**: `QBadge（中科院2025）`, `QBadge（高校分区）`, `QBadge（JCR2025）`, and `QBadge（JIF2025）`
- **CAS partition**: major category / minor categories / TOP, 1–4 quartile colors; minor categories are selectable and reorderable
- **University partition** (currently CUG only): T1–T6 by discipline; T1–T4 use the same colors as CAS, T5/T6 use separate colors
- **JCR 2025 category quartiles**: Q1–Q4 tags include a short category name and reuse the CAS 1–4 palette
- **Preferred JCR category**: defaults to the best category quartile; select a preferred category to override it, with automatic fallback when the journal is not listed there
- **2025 Journal Impact Factor**: centered, theme-aware numerals; numeric sorting, with special handling for `<0.1` and unavailable values
- **Hover details**: full category names, quartiles, ranks, and match methods; JCR tags list every category quartile
- **Abbreviations & aliases**: built-in index of 9,201 journal abbreviations; recognizes titles like `Atmos. Meas. Tech.` when ISSN is missing, plus manual abbreviation → full-title mappings
- **Custom column order**: reorder the four QBadge columns in Settings or drag their headers directly
- **Fully offline**: data is bundled; no network, no upload, no API key
- **Cross-platform**: Windows / macOS / Linux

> The university column currently supports **China University of Geosciences (Wuhan)** only. Other universities are not supported yet. If you want your school's catalog added, please open an Issue with the school name and catalog file.

## Installation

1. Download the latest `.xpi`: [Releases](../../releases/latest)
2. Zotero → Tools → Plugins → gear icon → Install Plugin From File…
3. Select the `.xpi` and restart Zotero
4. Right-click the item list header and enable `QBadge（中科院2025）`, `QBadge（高校分区）`, `QBadge（JCR2025）`, and/or `QBadge（JIF2025）`

> New columns are hidden by default and must be enabled once from the header context menu.

## Usage

Edit → Settings → QBadge:

### CAS partition

- Display: major + minor / major only / minor only
- TOP tag toggle and position
- Major/minor tag order
- Filter minor categories by major category
- Multi-select and numbered reorder (↑ / ↓ / ×)

### JCR 2025 category quartiles

- Tag format: short category name + quartile, such as `遥感Q1` or `地科Q2`
- Preferred category: defaults to “Auto (best category quartile)”; choose from 254 JCR categories
- When a preferred category is selected, QBadge uses it if the journal belongs to it; otherwise it falls back to the best category
- JCR has no CAS-style major/minor hierarchy; one journal may belong to multiple categories with different quartiles
- Hover details list every category quartile and rank

### 2025 Journal Impact Factor

- Separate numeric column, centered and automatically adapted to light/dark themes
- Matching order: print ISSN → eISSN → full title → journal abbreviation
- `<0.1` is shown as below 0.1 and sorted accordingly; unavailable JIF values appear as `—`

### University partition

- University: currently only China University of Geosciences (Wuhan)
- Discipline multi-select (defaults: Surveying and Mapping, Geography)
- Numbered reorder (↑ / ↓ / ×)

### Journal aliases

- For items with no ISSN and an abbreviated title
- Example: `Atmos. Meas. Tech.` → `Atmospheric Measurement Techniques`
- Matching order: ISSN → manual alias → full title → built-in abbreviation

### Column order and hover details

- Reorder the four QBadge columns with ↑/↓ at the bottom of Settings, or drag their headers directly
- Hover a tag to see full category names, quartiles, and ranks; JCR tags list all category quartiles for the journal

<p align="center">
  <img src="docs/images/cas-tooltip.png" alt="CAS partition tooltip" height="190">
  <img src="docs/images/cug-tooltip.png" alt="University partition tooltip" height="190">
  <img src="docs/images/jcr-tooltip.png" alt="JCR category quartile tooltip" height="190">
</p>

## Colors

<table>
  <thead>
    <tr>
      <th align="center" valign="middle">Tier</th>
      <th align="center" valign="middle">Color</th>
      <th align="center" valign="middle">Swatch</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">TOP</td>
      <td align="center" valign="middle">#8E44AD</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-top-v4.png" alt="TOP" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CAS Q1 / CUG T1 / JCR Q1</td>
      <td align="center" valign="middle">#C0392B</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q1-v4.png" alt="Q1" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CAS Q2 / CUG T2 / JCR Q2</td>
      <td align="center" valign="middle">#E67E22</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q2-v4.png" alt="Q2" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CAS Q3 / CUG T3 / JCR Q3</td>
      <td align="center" valign="middle">#F1C40F</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q3-v4.png" alt="Q3" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CAS Q4 / CUG T4 / JCR Q4</td>
      <td align="center" valign="middle">#7F8C8D</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q4-v4.png" alt="Q4" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CUG T5</td>
      <td align="center" valign="middle">#2E86C1</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-t5-v4.png" alt="T5" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">CUG T6</td>
      <td align="center" valign="middle">#85C1E9</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-t6-v4.png" alt="T6" width="80" height="26" align="absmiddle"></td>
    </tr>
  </tbody>
</table>

- CAS Q1–Q4, CUG T1–T4, and JCR Q1–Q4 share the same palette; TOP is purple.
- CUG T5 and T6 use blue.

## Data

<table>
  <thead>
    <tr>
      <th align="center" valign="middle">Data</th>
      <th align="center" valign="middle">Version</th>
      <th align="center" valign="middle">Coverage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">CAS Journal Ranking (中科院期刊分区表)</td>
      <td align="center" valign="middle">2025 (final official edition)</td>
      <td align="center" valign="middle">21,772 journals</td>
    </tr>
    <tr>
      <td align="center" valign="middle">Clarivate Journal Citation Reports</td>
      <td align="center" valign="middle">2025</td>
      <td align="center" valign="middle">22,643 journals<br>254 categories<br>32,215 journal-category records</td>
    </tr>
    <tr>
      <td align="center" valign="middle">China University of Geosciences (Wuhan)<br>journal catalog</td>
      <td align="center" valign="middle">2023</td>
      <td align="center" valign="middle">9,922 journals<br>38 disciplines</td>
    </tr>
  </tbody>
</table>

- The CAS table stopped updating in 2026; 2025 is the final edition.
- JCR 2025 includes 2025 JIF values and category quartiles. JCR has no major/minor hierarchy; one journal may belong to multiple categories.
- JCR quartiles default to the best category. A preferred category overrides this when available, with automatic fallback otherwise.
- Some AHCI/ESCI journals have a JIF but no JIF category quartile; the JCR column stays blank while the JIF column still shows the value.
- JCR data comes from Clarivate Journal Citation Reports and is provided for personal research reference.
- The CUG catalog is organized by discipline with T1–T6 levels; a journal may belong to multiple disciplines with different levels.
- The CUG catalog has no ISSN; matching uses ISSN mapping plus English/Chinese journal names.
- Built-in index of 9,201 journal abbreviations for ISSN-less, abbreviated titles.
- Unmatched journals are left blank (hover shows "not listed"); conference papers are not displayed.

## More universities

The university column currently bundles only the 2023 CUG catalog. Other schools are not supported yet.

To add your school, open an Issue with:

- School name
- Catalog name and version year
- Catalog file (Excel / PDF)
- Discipline and level definitions (e.g. T1–T5, A/B/C)

## Compatibility

- Zotero 8 / 9 / 10 / 11
- Windows / macOS / Linux
- **Zotero 7 and earlier are not supported**

## FAQ

- **The columns don't appear.**<br>
  Right-click the item list header and enable them.

- **A journal has no badges.**<br>
  It may not be in the corresponding catalog. The university column supports Chinese journal names; the CAS table covers English journals only. If the title is abbreviated and ISSN is missing, QBadge tries the built-in abbreviation index; if that fails, add a manual alias in Settings.

- **Why is TGRS a Q2 in the CAS minor category?**<br>
  CAS major and minor categories use different algorithms. TGRS is Q1 Top in Geosciences (major) but Q2 in Remote Sensing (minor).

- **Why does MDPI's Remote Sensing have no CUG Geography tier?**<br>
  In the 2023 CUG catalog, it appears only under Surveying and Mapping, Information and Communication Engineering, Geo-information, and Safety Science — not Geography.

- **Why do JCR tags include a category name?**<br>
  JCR quartiles are category-specific, and the same journal can have different quartiles in different categories. Tags show a short category name plus the quartile; hover details show full names and ranks.

- **Why can a journal have a JIF but no JCR quartile?**<br>
  Some AHCI/ESCI journals have a JIF but are not assigned a JIF category quartile. The JIF column still shows their value.

- **Why is there no hover tooltip?**<br>
  Hover over the tag itself. The tooltip lists full categories, quartiles, and ranks, or shows “not listed” when unmatched.

- **Zotero says the plugin is unsigned.**<br>
  This is normal for local installation; continue the installation.

## Privacy

The plugin runs fully offline and does not collect or transmit any data.

## Feedback

Please use [Issues](../../issues) and include your Zotero version, OS, and a screenshot.

## License

QBadge is closed-source software. This repository provides only the installer and documentation; no source code is included.

- Free for personal, non-commercial use; sharing the unmodified original installer is allowed.
- Decompiling, modifying, redistributing modified versions, or commercial use is prohibited.
- The journal classification data was personally collected; copyright belongs to the original institutions and it is provided for personal research reference only. It will be removed upon a rights holder's request.

## Acknowledgements

- CAS National Science Library journal ranking
- Clarivate Journal Citation Reports (JCR)
- China University of Geosciences (Wuhan) journal catalog
- The Zotero plugin community
