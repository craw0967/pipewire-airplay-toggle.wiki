This page lists all the releases of the PipeWire AirPlay Toggle extension, as they correspond with the official GNOME Extensions website, along with release notes for each version.

Please review the [Future Enhancements](#) page before requesting new features, as they may already be planned, requested, or previously rejected.

## Version 7

### Status
- [In Development](#in-development)

### Status Reason
- Work is ongoing.

### Release Notes

#### Completed
- Refactored code to make it more modular and maintainable
  - Broke each class out into its own JS file
  - Created a utils.js file to store reusable utility functions
  - Cleaned up code and added full JSDoc comments
- Added support for localization translations
- Wrote a packaging script to ensure extension is properly packaged for all supported GNOME versions before uploading
  - This helps ensure that all required files are included and that the extension is not rejected in code review for packaging issues.

#### In Progress
- Improved repository documentation and the README file
- Support added for PulseAudio

## Version 6

### Status
- [Active](#active)

### Release Notes
- Updated metadata to confirm support for GNOME 49

## Version 5

### Status
- [Rejected](#rejected)

### Status Reason
- Packaged extension was missing compiled gsettings schema file required by GNOME 45 (Later versions of GNOME don't require pre-compiled gschema settings)

## Version 4

### Status
- [Active](#active)

### Release Notes
- Added support for user preferences
- Users can now set preferences for the following:
  - Customize the look of the status indicator by select from five different Indicator Icons.
  - Show/hide the status indicator icon
  - Enable/disable debug statements. Especially useful when debugging via a nested GNOME Shell.
- Lightly refactored the code in preparation for future enhancements.
  - Created a constants config file to store constants and to allow creation of new preferences using metadata instead of code.
  - Moved error and debug logging functions to a separate file.

## Version 3

### Status
- [Active](#active)

### Release Notes
- Updated metadata to confirm support for GNOME 48

## Version 2

### Status
- [Inactive](#inactive)

### Status Reason
- Code and features are redundant with Version 3

### Release Notes
- Initial approved release
- Supports toggling on and off the 'module-raop-discover' PulseAudio module via PipeWire.
- Provides a Quick Settings Toggle button to quickly and easily enable and disable the module
- Monitors PipeWire events for changes to the module status either via this extension or the PipeWire CLI tools
- Provides status of the module (whether it's on or off) via a Music Note Status Indicator Icon
- Supports GNOME 45, 46, and 47

## Version 1

### Status
- [Rejected](#rejected)

### Status Reason
- Needed to remove unnecessary code, replace generic function names, and replace a synchronous spawn method with an asynchronous one.


# Status Descriptions

### In Development
The release is currently in development.

### Active
The release is currently active and being used by users.

### Inactive
The release has been made inactive and unavailable because it has been superseded by another version.

### Rejected
The release was rejected for various reasons, such as missing files or code issues.