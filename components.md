# Components

- Header/nav: semantic `header` and labelled `nav`; active link uses
  `aria-current=page`.
- Button-link: an `a` with visible download/request label; rest, hover, focus,
  and active states come from shared CSS.
- Status strip: `dl` for version/platform/signing state, not a visual-only grid.
- Warning: bordered `aside` with an explicit heading; color is not the only cue.
- Proof table: captioned `table` with scoped column headers and mobile scroll.
- Code block: selectable command text with wrapping; no custom copy control.
- Prose: 68ch content wrapper with ordered heading levels.
- Footer: repeated legal/support navigation and release ownership boundary.

Do not introduce dialog, toast, menu, tab, or custom form primitives unless a
real interaction requires them.
