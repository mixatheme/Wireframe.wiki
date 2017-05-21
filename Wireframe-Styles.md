NOTE: THIS WIKI PAGE WAS WRITTEN WAY BACK IN 2015 FORE WIREFRAME ALPHA. WE ARE CURRENTLY IN THE PROCESS OF UPDATING THESE DOCS HOPEFULLY FOR A JUNE 2017 RELEASE. THANK YOU FOR YOUR PATIENCE.

##style.scss
```css
@import "theme";
```

##framework.scss
```css
@import "framework/bootstrap";
```

##theme.scss
```css
/**
 * 01. Config.
 */
@import "theme/_vars/vars";
@import "theme/_mixins/mixins";

/**
 * 02. Modules.
 */
@import "all/modules/fouc";
@import "all/modules/accessibility";
@import "all/modules/alignments";
@import "all/modules/clearings";

/**
 * 03. Header.
 */
@import "theme/header/header";
@import "theme/navigation/menu";

/**
 * 04. Primary.
 */
@import "theme/primary/posts-and-pages";
@import "theme/primary/comments";

/**
 * 05. Secondary.
 */
@import "theme/secondary/secondary";
@import "theme/secondary/archive";
@import "theme/secondary/calendar";
@import "theme/secondary/archive";
@import "theme/secondary/categories";
@import "theme/secondary/meta";
@import "theme/secondary/nav-menus";
@import "theme/secondary/pages";
@import "theme/secondary/recent-comments";
@import "theme/secondary/recent-entries";
@import "theme/secondary/search";
@import "theme/secondary/tag-cloud";

/**
 * 06. Colophon.
 */
@import "theme/colophon/footer";

/**
 * 07. Media.
 */
@import "all/media/media";
@import "all/media/captions";
@import "all/media/galleries";

/**
 * 08. Print.
 */
@import "all/print/print";

/**
 * 09. Extend.
 */
@import "all/extend/infinite-scroll";

/**
 * 10. Breakpoints.
 */
@import "all/breakpoints/breakpoints";
```

##print.scss
```css
/* @TODO */
```

##rtl.scss
```css
/* @TODO */
```