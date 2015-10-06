# v4.4.0

* Updated to support [WinJS 4.4](https://github.com/winjs/winjs/wiki/Changelog)

# v4.3.0

* Updated to support [WinJS 4.3](https://github.com/winjs/winjs/wiki/Changelog)

# v4.0.0

* Updated to support [WinJS](https://github.com/winjs/winjs/wiki/Changelog) 4.2 ([6cf3091](https://github.com/winjs/angular-winjs/commit/6cf30914fa214c8eb02ed7bb68b04094a3ce895d))

## Breaking Changes
* Removed the `win-nav-bar`, `win-nav-bar-container`, and `win-nav-bar-command` directives. If you were using a `win-nav-bar-command` inside of a `win-splitview`, you should now be using a `win-split-view-command` instead. ([e712f96](https://github.com/winjs/angular-winjs/commit/e712f960c86ce404549fb0711d960987836b3c6b))

## New Features
* Introduced the `win-splitview-command` directive. ([e712f96](https://github.com/winjs/angular-winjs/commit/e712f960c86ce404549fb0711d960987836b3c6b))

# v3.1.1
* Updated to support WinJS 4.1 ([bb60a36](https://github.com/winjs/angular-winjs/commit/bb60a36175ba4fb7896bf686b2c87ac3091eefbc))

## Bug fixes
* Fixed: nested function literal violates strict mode, breaking Safari on Mac and iOS. ([aa1a683](https://github.com/winjs/angular-winjs/commit/aa1a68317b56acaa3f3a835603dea67d6f382c60), [#47](https://github.com/winjs/angular-winjs/pull/47))