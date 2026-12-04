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

Current-member portrait framing is stored in `people/Current.json` under
`photo_framing`, keyed by member name. The website displays these portraits in
3:5 frames around a centered 3:4 composition, enlarged uniformly to fill the
frame height and cropped at the sides without changing the source photos.
`scale` controls size (1 is the default), `position_y` controls the crop anchor
(0 top, 50 center, 100 bottom), and `offset_x` / `offset_y` move the photo by a
percentage of the inner 3:4 composition. A hex
`background` color can match a photo's background when adding headroom.
The current settings use Siyuan Zhang as the visual reference. Yan Lu's PI
portrait and alumni detail portraits use their existing independent layouts.
