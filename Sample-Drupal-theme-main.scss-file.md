```
// Include Foundation
@import '../design-system/it-osu-pl-drupal/_settings.scss';
@import '../node_modules/foundation-sites/scss/foundation';

// Global styles.
@include foundation-global-styles;
@include foundation-forms;
@include foundation-typography;

// Grids.
@include foundation-xy-grid-classes;

// Other components.
@include foundation-table;
@include foundation-button;

// Add partials from it-osu-pl patterns.
@import '../design-system/it-osu-pl-drupal/**/_*.scss';

// Add partials from this theme.
@import 'base/**/*.scss';
@import 'components/**/*.scss';

// Temporary fixes.
@import 'hacks';
```