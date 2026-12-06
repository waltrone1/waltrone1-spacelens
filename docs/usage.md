# WALTRONE SpaceLens – Usage Guide

**Version 1.1.7.0**

**Powerful · Simple · Secure · Independent · Connected**

---

## 1. Introduction

WALTRONE SpaceLens is a free Windows storage analysis
and reporting tool developed by WALTRONE.

It helps users, administrators and IT technicians
understand storage usage, identify large files and
folders, analyze file categories and detect duplicates.

The application is designed for local drives, external
storage, folders and UNC network paths.

---

## 2. Download and Installation

Download WALTRONE SpaceLens from an official
distribution channel:

- [Microsoft Store](https://apps.microsoft.com/detail/9nl0wmhp70xg)
- [GitHub Releases](https://github.com/waltrone1/waltrone1-spacelens/releases)
- [heise Download](https://www.heise.de/download/product/waltrone1-spacelens)
- [WALTRONE Website](https://waltrone.de/)

### Microsoft Store

1. Open the Microsoft Store.
2. Search for WALTRONE SpaceLens.
3. Install the application.
4. Launch SpaceLens from the Windows Start menu.

### GitHub Releases

1. Open the official GitHub Releases page.
2. Select the appropriate release package.
3. Follow the installation instructions provided
   with the release.
4. Start WALTRONE SpaceLens.

Always check the version and release information.

WinGet distribution is planned and will be announced
after successful package approval.

---

## 3. Main Interface

![Main overview](../screenshots/01-overview.png)

The main interface provides:

- Quick drive selection
- Manual path input
- Folder selection
- Scan and cancellation controls
- Total logical file size
- File and folder counts
- Storage category overview
- Folder tree
- Top 50 folders
- Top 50 files
- Duplicate detection
- Graphical storage visualization
- Export options

---

## 4. Scan Targets

SpaceLens supports different types of storage locations.

Examples:

```text
C:\
D:\
C:\Users
C:\Temp
C:\Projects
\\server\share
\\server\share\folder
```

Supported scan targets include:

- Local folders
- Local drives
- External drives
- USB storage
- Network shares
- UNC network paths
- File server directories

The application uses the access permissions available
to the current Windows user.

Only scan locations you are authorized to access.

---

## 5. Starting a Scan

1. Start WALTRONE SpaceLens.
2. Select a drive or enter a folder or UNC path.
3. Click Start Scan.
4. Allow the scan to complete.
5. Review the results.
6. Explore folders, files and categories.
7. Run duplicate detection if needed.
8. Export results for further analysis or documentation.

Large drives, network shares and directories containing
many files may require additional processing time.

Use the cancellation button if you need to stop a scan.

### Understanding File Sizes

SpaceLens displays logical file sizes.

Logical file sizes may differ from actual disk allocation
because of compression, sparse files, filesystem behavior
and other storage technologies.

Scan results should therefore not be treated as an exact
measurement of physically recoverable disk space.

---

## 6. Graphical Storage Visualization

![Graphical storage overview](../screenshots/02-sunburst.png)

The graphical overview helps visualize storage
distribution and identify storage-intensive areas.

Typical use cases:

- Identifying large storage areas
- Reviewing folder size distribution
- Understanding storage relationships
- Preparing cleanup decisions
- Presenting storage analysis results

Use the graphical overview together with the detailed
folder and file lists.

---

## 7. Folder Tree

![Folder tree](../screenshots/03-folder-tree.png)

The folder tree provides a structured overview of
the scanned directory hierarchy.

Depending on the selected view, information includes:

- Folder name
- Logical file size
- Percentage of storage usage
- Number of files
- Number of folders
- Folder path

The folder tree is useful for identifying storage-heavy
directories without manually opening every folder
in Windows Explorer.

---

## 8. File Category Details

![Category details](../screenshots/04-category-details.png)

SpaceLens groups files into categories to help users
understand which types of data occupy storage space.

Possible categories include:

- Documents
- Images
- Videos
- Audio
- Archives
- Backups
- Source code
- Executables
- Log files
- Virtual machine files
- Other files

Select a category to explore its associated files.

File categories are intended to support analysis and
do not determine whether individual files are safe
to delete.

---

## 9. Duplicate Detection

![Duplicate finder](../screenshots/05-duplicate-finder.png)

Duplicate detection helps identify files that may
exist multiple times within the scanned location.

Recommended workflow:

1. Complete a storage scan.
2. Open the duplicate detection view.
3. Start duplicate detection.
4. Review the resulting duplicate groups.
5. Compare file names, locations and intended usage.
6. Select only files that are no longer required.
7. Review any removal confirmation carefully.

Important:

- Duplicate detection may take longer on large file sets.
- Identical file contents do not mean that a file is
  unnecessary.
- Backup copies and application files may intentionally
  exist in multiple locations.
- SpaceLens does not automatically decide which files
  should be deleted.
- File removal requires deliberate user action.

Do not assume that deleted files can always be restored
through the Windows Recycle Bin.

Network locations and certain storage configurations
may behave differently.

Always maintain appropriate backups.

---

## 10. Category Overview

![Category overview](../screenshots/06-category-overview.png)

The category overview provides a visual summary of
storage usage by file type.

This helps identify which types of files consume
the largest amount of space.

Typical use cases:

- Storage cleanup planning
- Backup analysis
- Media storage review
- File server analysis
- Migration preparation
- Storage documentation

---

## 11. Largest Folders and Files

![Largest folders](../screenshots/07-largest-folders.png)

SpaceLens provides dedicated views for:

- Top 50 folders
- Top 50 files

These views help identify large storage consumers
quickly.

Common examples include:

- ISO images
- ZIP archives
- Video files
- Virtual machine disks
- Backup files
- Database exports
- Log files
- Installer packages

Large files are not necessarily unnecessary files.

Always verify their purpose before moving, archiving
or deleting them.

---

## 12. Reports and Exports

SpaceLens supports the following export formats:

| Format | Purpose |
| --- | --- |
| HTML | Human-readable storage analysis reports |
| CSV | Spreadsheet analysis and comparison |
| JSON | Structured data processing and automation |

### HTML Reports

HTML reports can be used for:

- Technical documentation
- Storage reviews
- Support cases
- Cleanup planning
- Migration preparation
- Before and after comparisons

### CSV Export

CSV files can be processed using applications such as:

- Microsoft Excel
- LibreOffice Calc
- Power BI
- Custom scripts

### JSON Export

JSON files can be useful for:

- Structured data processing
- Automation workflows
- Custom dashboards
- Internal IT tools
- Technical comparisons

### Privacy Notice

Exported reports may contain confidential information,
including:

- File names
- Folder names
- User names
- Internal directory structures
- Network paths

Always review exported information before sharing it
with other people or external services.

---

## 13. Appearance and Language

WALTRONE SpaceLens supports:

- German language
- English language
- Light appearance
- Dark appearance
- Multiple color themes

Appearance settings can be adjusted through the
application settings.

The interface is designed to provide a consistent
and accessible Windows desktop experience.

---

## 14. Software Updates

WALTRONE SpaceLens integrates the
**WALTRONE Update Standard 1.0**.

For Microsoft Store installations, open:

```text
Help > Software Update
```

German interface:

```text
Hilfe > Softwareupdate
```

The software update dialog provides:

- Automatic update checks at application startup
- Manual update checks
- Update availability information
- Update installation controls
- Optional automatic Store installation
- Direct access to the Microsoft Store

### Automatic Update Checks

Automatic update checks are enabled by default.

When a Store update is available, the application
can inform the user about the available update.

### Automatic Installation

Automatic Store installation is optional.

It is intended for idle, safe application sessions
where no active work would be interrupted.

The Microsoft Store may require additional
user confirmation.

Complete ongoing work before installing updates.

### Update Channels

Microsoft Store installations receive updates through
the Microsoft Store infrastructure.

GitHub release packages should be updated through
the corresponding official distribution channel.

The Store update mechanism should not be assumed
to update classic Windows installations.

WinGet support is planned.

---

## 15. Recommended Cleanup Workflow

For safe and controlled storage cleanup:

1. Scan the selected drive or directory.
2. Review the storage summary.
3. Identify the largest folders.
4. Identify the largest files.
5. Review file categories.
6. Run duplicate detection if required.
7. Export an analysis report if needed.
8. Verify which files are no longer required.
9. Create appropriate backups.
10. Perform cleanup carefully.
11. Verify that important files remain available.
12. Run another scan to compare the results.

SpaceLens supports storage analysis and informed
cleanup decisions.

It does not replace professional backup, retention
or storage management procedures.

---

## 16. Troubleshooting

### The scan takes a long time

Possible reasons:

- Large storage volumes
- High file counts
- Slow network connections
- Server response times
- Antivirus scanning
- Storage performance

Recommended actions:

- Scan smaller directories first.
- Avoid scanning entire file servers at once.
- Check network and storage performance.
- Avoid unnecessary scans during peak usage.
- Allow sufficient time for duplicate detection.

Do not disable security software simply to improve
scan performance.

### Some folders cannot be accessed

Possible reasons:

- Missing permissions
- Protected system folders
- Locked files
- Unavailable network shares
- Filesystem restrictions

Access errors do not necessarily mean that the entire
scan has failed.

Check the affected paths and permissions.

Use the least privileges necessary for the task.
Do not run the application as Administrator unless
there is a specific authorized reason.

### Network scans are slow

Try the following:

- Scan smaller subfolders.
- Check network connectivity.
- Check file server performance.
- Verify access permissions.
- Avoid peak usage periods.

### The application does not start

Try the following:

- Verify that the application was obtained from an
  official distribution channel.
- Check whether the installed version is current.
- Restart the application.
- Restart Windows if necessary.
- Check Windows security notifications.
- Review antivirus or endpoint protection events.

Do not bypass security warnings without investigating
their cause.

Report unexpected security detections to WALTRONE.

### The HTML report does not open

Try the following:

- Check whether the report file was created.
- Verify that the destination folder is accessible.
- Open the report manually in a browser.
- Export the report again if necessary.

### Duplicate cleanup did not free the expected space

Logical file sizes may differ from actual disk allocation.

If files were moved to the Windows Recycle Bin,
storage may not be fully released until the Recycle
Bin is emptied.

Always review its contents before permanently
deleting files.

### No software updates are available

If the software update dialog reports that no Store
updates are available, the installed version may
already be current.

Update availability can differ during staged
distribution and certification processes.

For Microsoft Store installations, you can also
check directly through the Microsoft Store.

---

## 17. Security and Responsible Use

WALTRONE SpaceLens is designed to support responsible
storage analysis.

Important recommendations:

- Download software only from official sources.
- Keep the application up to date.
- Use appropriate access permissions.
- Review scan results before making cleanup decisions.
- Maintain appropriate backups.
- Protect exported reports and confidential information.
- Do not disable antivirus or endpoint protection.
- Use test environments where appropriate.
- Report unexpected behavior and security concerns.

No software can guarantee complete protection against
vulnerabilities, unexpected behavior or incorrect results.

---

## 18. What SpaceLens Does Not Do

WALTRONE SpaceLens does not:

- Automatically determine which files are safe to delete.
- Automatically clean up storage without user action.
- Replace professional backup solutions.
- Replace storage retention policies.
- Guarantee complete access to every file or directory.
- Guarantee that logical file sizes correspond exactly
  to physically occupied storage.

Users remain responsible for their cleanup decisions.

---

## 19. Typical Use Cases

WALTRONE SpaceLens can assist with:

- Identifying why a drive is nearly full
- Finding large files and directories
- Reviewing user profile storage
- Analyzing external drives
- Reviewing file server storage
- Finding duplicate files
- Preparing storage migrations
- Documenting storage usage
- Supporting IT administration and helpdesk workflows
- Creating before and after cleanup reports

---

## 20. Support and Project Information

| Property | Information |
| --- | --- |
| Product | WALTRONE SpaceLens |
| Version | 1.1.7.0 |
| Publisher | WALTRONE |
| Platform | Microsoft Windows |
| Collection | WALTRONE Community Tools |
| License | WALTRONE Community License |
| Distribution | Microsoft Store and GitHub Releases |
| WinGet | Planned |

Official resources:

- [WALTRONE Website](https://waltrone.de/)
- [GitHub Repository](https://github.com/waltrone1/waltrone1-spacelens)
- [GitHub Releases](https://github.com/waltrone1/waltrone1-spacelens/releases)
- [Issue Reporting](https://github.com/waltrone1/waltrone1-spacelens/issues)
- [README](../README.md)
- [Changelog](../CHANGELOG.md)
- [License](../LICENSE)

This repository is maintained for software distribution,
documentation, screenshots and release information.

New application source code and internal build files
are not intended for public distribution.

---

## 21. License and Disclaimer

WALTRONE SpaceLens is provided free of charge under
the terms of the WALTRONE Community License.

The software is provided as-is, subject to the
applicable license terms and statutory rights.

Always verify analysis results and maintain appropriate
backups before making cleanup decisions.

For further information, see the [LICENSE](../LICENSE).

---

**WALTRONE**

*Software. With character.*

*Software. Mit Charakter.*

**Powerful. Simple. Secure. Independent. Connected.**
