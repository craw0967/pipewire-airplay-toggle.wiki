## Steps to complete before packaging extension and merging to 'main'
- Complete a code review
    - No generic class names
    - Run ESLint
    - Correct formatting and other issues
    - Remove excess logging
- Fully test the extension
    - TODO - Add *UAT* steps
- Compile the gschema for the current version
- Confirm .pot file metadata is up to date
- Update version details in extension.js comments
- Package the extension
    - Ensure the `package_extension.sh` script is up to date
    - Run the script
    - Validate package contents are correct

## References
- [GNOME Extensions Developer Guide](https://gjs.guide/extensions/development/creating.html)
- [PipeWire Documentation](https://docs.pipewire.org/index.html)