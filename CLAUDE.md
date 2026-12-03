# Notes for Claude Code

- The theme files listed in `MUSEUM-THEME.md` are a copy of the cb-museum-theme gem.
  Never edit them here: fix the gem (https://github.com/nakamura196/cb-museum-theme), then refresh the
  copy with `ruby script/vendor_copy.rb <this repository>` in a checkout of cb-museum-theme (`--check` to verify).
- `_includes/museum-nav-extra.html` is the one file a site may change (an empty slot for menu items).
