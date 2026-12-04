# Website recovery resources

assets/: browser-ready chip images, PDFs and group photographs.
data/: authoritative Hugo structured data for the current website. Edit publications.json here when updating papers; the main repository's root data/ directory is a legacy copy and is not mounted by Hugo.
originals/: editable chip artwork and merged publication metadata.

The main PowerXLab repository pins this Resources repository as a Git submodule.
Restore with git clone --recurse-submodules https://github.com/power-x-lab-web/PowerXLab.git
Build with Hugo extended 0.159.2. No original D: drive folders are required.

Commit and push this Resources repository first, then update and push the main
repository's Resources submodule pointer. Both repositories are needed to restore
the website. The main repository README contains the complete recovery steps.
