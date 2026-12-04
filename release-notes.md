Pending changes
===============

Fixes:
- [Fix #5](https://github.com/orthanc-server/orthanc-advanced-storage/issues/5): 
  NamingScheme `"{01(UUID)}/{23(UUID)}/{UUID}{.ext}"` is interpreted literally rather using first four characters of UUID to create subfolders.
- When `OverwriteInstances` is set to `true`, reject any NamingScheme that does not contain the UUID since
  we are currently not handling the overwrite correctly.


0.3.2 (2026-08-25)
==================

Changes:
- Added a new `DelayedDeletion.MaxDeletionTime` configuration to
  avoid spurious error messages on systems that might require a
  lot of time to delete a file e.g. when
  an anti-virus can block the file system for a few seconds.

Fixes:
- [Fix #4](https://github.com/orthanc-server/orthanc-advanced-storage/issues/4): 
  Moving an attachment to the storage it is already on deletes the only copy of the file.


0.3.1 (2026-04-23)
==================

Internals:
- Fix compilation with some macOS compilers.


0.3.0 (2026-04-13)
==================

Changes:
- Added a new `Indexer.EnableVerboseLogs` configuration to display the file/folder 
  currently being processed by the indexer.
- Added more logs to show the read/write bandwidth
- Take into account the "DeidentifyLogs" configuration in Orthanc to remove PHI
  from logs.

Fixes:
- Fix #3: Added support for `InstitutionName` in the `NamingScheme`
- Fix handling of exceptions in callbacks

Internals:
- use latest Queues methods in SDK 1.12.10
- small opti: when creating an attachment, don't retrieve the DICOM tags if we use 
  the default naming scheme


0.2.3 (2025-12-08)
==================

Fixes:
- Fix version number

Internals:
- updated to latest Orthanc Framework


0.2.2 (2025-09-22)
==================

Internals:
- Fix compilation with old compilers.


0.2.1 (2025-09-19)
==================

Fix:
- Indexed files with `"TakeOwnership": false` and the default `NamingScheme` could not be read back.


0.2.0 (2025-09-09)
==================

Fix:
- Added support for Cyrillic and other non ASCII-only path on Windows systems.


0.1.1 (2025-06-16)
==================

Fix:
- Adopted files were not saved correctly in DB if the NamingScheme was the default one.


0.1.0 (2025-06-16)
==================

initial release
