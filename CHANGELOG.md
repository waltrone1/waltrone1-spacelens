# Changelog

All notable changes to **WALTRONE SpaceLens** are documented in this file.

This application is part of the **WALTRONE Community Tools** collection.

**Powerful · Simple · Secure · Independent · Connected**

---

## [1.1.7.0] - 2026-12-06

### Added

- Integration of the WALTRONE Update Standard 1.0
- Dedicated software update dialog
- Automatic update checks at application startup
- Manual Microsoft Store update checks
- Optional automatic Store update installation for idle, safe sessions
- Direct access to the Microsoft Store
- Clear update availability and installation status

### Current Application Features

- Modern WALTRONE desktop interface
- German and English language support
- Light and dark appearance
- Multiple customizable color themes
- Local drive, folder and UNC network path analysis
- Interactive graphical storage visualization
- Detailed folder tree analysis
- Top 50 folders and top 50 files
- File category overview and detailed category analysis
- Duplicate file detection
- CSV and JSON export
- HTML report generation
- Access and permission error reporting

### Documentation

- Updated bilingual README in English and German
- Seven new application screenshots
- Updated WALTRONE Community License
- Updated repository configuration
- Improved product and safety documentation
- Consistent WALTRONE branding
- Transition to a dedicated distribution and documentation repository

### Distribution

- Microsoft Store version 1.1.7.0
- GitHub distribution update
- Preparation for WinGet distribution
- New application source code and internal build files are no longer intended for public distribution

### Validation

Successfully verified on 2026-12-06:

- Microsoft Store update from 1.1.6.0 to 1.1.7.0
- Successful application startup after updating
- Correct installed package version
- Microsoft Store package signature
- Windows package status: OK
- Integrated software update dialog
- Automatic update check enabled by default
- Optional automatic installation setting
- Correct status display when no Store updates are available
- Update installation button disabled when no update is available

### Pending Validation

- Automatic detection of a future available update
- In-application installation of a subsequent Store update
- Automatic installation under safe idle conditions
- Settings persistence across updates
- Classic Windows installer validation
- WinGet installation, update and uninstallation validation

### Safety Notes

- Storage analysis does not automatically delete, move or modify files.
- Cleanup and duplicate removal require deliberate user action.
- Logical file sizes may differ from actual disk allocation.
- Protected folders may result in incomplete scan results.
- Exported reports may contain confidential information.
- Microsoft Store updates may require user confirmation.

---

## [1.0.0.0] - 2026-05-06

### Added

- Initial public release of WALTRONE SpaceLens
- Windows storage analysis for folders and drives
- Support for local paths and UNC network paths
- Quick drive selection buttons
- Folder tree view with size, percentage, file count, folder count and path
- Top folders overview
- Top files overview
- File category overview
- Category detail view
- Duplicate file detection
- CSV export
- JSON export
- HTML report generation
- Graphical storage overview
- Treemap-style folder usage visualization
- Error summary for permission and access issues
- Modern Windows desktop interface
- Application icon
- PyInstaller / py2exe build files
- Initial GitHub repository structure
- README, LICENSE, CHANGELOG, screenshots and documentation

### Notes

- WALTRONE SpaceLens is a storage analysis tool.
- The application does not automatically delete, move or modify files.
- Large drives, protected folders or network paths may take longer to scan.
- Windows permissions may prevent access to certain folders.

---

## Versioning

WALTRONE SpaceLens uses the following version format:

```text
MAJOR.MINOR.PATCH.BUILD
```

Version numbers may differ between distribution channels during staged releases and certification processes.

---

## Official Distribution Channels

- [Microsoft Store](https://apps.microsoft.com/detail/9nl0wmhp70xg)
- [GitHub Releases](https://github.com/waltrone1/waltrone1-spacelens/releases)
- [heise Download](https://www.heise.de/download/product/waltrone1-spacelens)
- [Official WALTRONE Website](https://waltrone.de/)

---

## License

WALTRONE SpaceLens is provided under the terms of the [WALTRONE Community License](LICENSE).

---

**WALTRONE**

*Software. Mit Charakter.*

**Powerful. Simple. Secure. Independent. Connected.**
