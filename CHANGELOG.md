# Changelog

## [Table of Contents]
- [Unreleased](#unreleased)
- [2.2.0](#220---2026-09-14
- [2.1.0](#210---2026-08-24
- [2.0.1](#201---2026-05-02
- [2.0.0](#200---2026-04-28
- [1.3.0](#130---2026-01-12
- [1.2.0](#120---2025-12-23
- [1.1.1](#111---2025-12-13
- [1.1.0](#110---2025-12-12)
- [1.0.0](#100---2025-11-29)

## [Unreleased][]
### Added
- Installation: initial support for [foo_js_panel](https://github.com/santiagorod92/foo_js_panel) v1.17.2+. Note any errors regarding scripts on such JS-Host should be reported to component dev first.
### Changed
- Helpers: updated helpers.
- Helpers: replaced nircmd.exe with nircmdc.exe so all recycle bin errors are directly handled by console.
- Installation: fonts installation is no longer needed when using JSplitter. Fonts will be directly loaded on real time, without system wide installation.If any font is missing (Unix systems), install required fonts from [here](https://github.com/regorxxx/foobar2000-assets/tree/main/Fonts) either system-wide or use the user fonts feature as seen [here](https://hydrogenaudio.org/index.php/topic,130149.msg1090600.html#msg1090600).
- Installation: new user fonts feature which allows to override or load any custom font in JSplitter by adding them at '[FB2K_PROFILE]\js_data\fonts' folder. Additionally package has real time built-in support for up to 7 different popular emoji fonts (also for flags), ready to be used at any custom font field. See [here](https://hydrogenaudio.org/index.php/topic,130149.msg1090600.html#msg1090600) for more info.
- Installation: package description will now contain the build timestamp ('Package built: YYYY/MM/DD hh:mm') as first line; meant to be used on nightlies (which don't follow semVer).
- Installation: new installations will use D2D draw mode by default.
- Installation: added support for [foo_component_update_checker](https://github.com/p2ashiura/foo_component_update_checker). Those who use that component, will get automatic notifications about package updates from now on (not nightlies).
- Installation: minimum JSplitter version is now v4.4.6+ or v3.9.14+.
- Installation: minimum foobar2000 version is now v1.6.20.
### Removed
### Fixed

## [2.2.0] - 2026-09-14
### Added
### Changed
- UI: support for D2D draw mode has been changed at the properties panel to ('- Draw mode: GDI (0), D2D (1)'). After script update, it will need to be set again if desired.
- Helpers: updated helpers.
### Removed
### Fixed
- Fixed UTF-8 script files without BOM not being properly recognized on windows.

## [2.1.0] - 2026-08-24
### Added
- UI: added new setting to control panel processing when panel is not visible (true by default), so changes are immediately displayed on panel visibility switching, without delays. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1083496.html#msg1083496).
- UI: added fallback to front art setting for Art by TF (background setting), if no file was found.
- UI: added new mask effect setting to background. See [here](https://hydrogenaudio.org/index.php/topic,112914.msg1084108.html#msg1084108).
- UI: added new img counter setting to background while using Art by TF mode. See [here](https://hydrogenaudio.org/index.php/topic,116669.msg1083339.html#msg1083339).
- UI: file/folder (by TF) modes now allow Microsoft MS-DOS wildcards at end of path. See [here](https://ss64.com/nt/syntax-wildcards.html).
- UI: new art matching file sorting for file/folder (by TF) modes: creation date, explorer order and random order.
Added mask files.
- UI: added support for .webp images on background. Note it requires codec installation on system, i.e. [this](https://apps.microsoft.com/detail/9pg2dk419drg?hl=en-GB&gl=GB) or [this](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/WebpCodecSetup.exe) and a system restart.
- Configuration: added new "userAgent" (Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36) and "curlImpersonate" (curl_firefox147.bat) at global settings (globSettings.json) for arbitrary downloads using curl and/or JS-host methods.
- Helpers: added curl-impersonate.exe v1.5.6. See [here](https://github.com/lexiforest/curl-impersonate).
### Changed
- UI: rounded gradient bar fill is now the default style for first installations.
- UI: support for dark themed popups if JS host allows it.
- UI: improvements on dynamic colors handling in some cases where main colors have low luminance.
- Readme: improve docs to ensure panel size or elements size is adjusted at first installations. See [Issue 3](https://github.com/regorxxx/Volume-Seekbar-SMP/issues/3).
- Helpers: code cleanup.
- Helpers: updated helpers.
### Removed
### Fixed
- UI: improved behavior when there is not enough space to draw some elements, resizing to lower scales or even disabling them completely. See [Issue 3](https://github.com/regorxxx/Volume-Seekbar-SMP/issues/3).
- UI: improved blend color mode to use a mix of CUI/DUI colors when no art is available (like Biography and Library-Tree-SMP do).
- Fix link at package description. See [Issue 2](https://github.com/regorxxx/Volume-Seekbar-SMP/issues/2).
- Helpers: updated curl.exe to v8.20.0-slim. See [here](https://github.com/lordmulder/cURL-build-win32).
- Helpers: updated 7za.exe to v26.01. See [here](https://www.7-zip.org/download.html).

## [2.0.1] - 2026-05-02
### Added
### Changed
### Removed
### Fixed
- Fix version number not changed on previous version, triggering auto-update message on every startup.

## [2.0.0] - 2026-04-28
### Added
- UI: added support for D2D draw mode if JS Host supports it (currently only JSplitter 3.7.8+ or 4.1.0+). It must be set per instance, at the properties panel ('Draw mode: GDI (0), D2D (1)'). If JS Host doesn't support it, it will fallback to GDI. Note D2D mode may produce UI artifacts under Wine or not be fully equivalent to GDI, use at your own consideration and only report problems to JS host component devs.
- UI: ported all background art effect settings to D2D effects. Note bloom will render in a similar way to GDI+ but mute and edge are noticeably different. There is a new setting while using D2D draw mode (see above) to force the GDI+ effect looks, in case D2D draw mode is preferred but also the previous effect looks. In the future, if the list of D2D effects is expanded, enabling that setting will make these new effects unavailable (since they will not have a GDI+ counterpart).
- UI: added multiple new background art effects and image histogram while using D2D draw mode. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1079362.html#msg1079362).
- UI: added new art mode 'By priority' which lets you set different art types by priority order to use if one is not available for current track. The submenu will show the list of art types set and the parent menu the actual one used. This feature also allows to specify between default, stub or embedded art (contrary to the other modes). Works like 'Album art' script bundled with JSP3 panel, see [here](https://hydrogenaudio.org/index.php/topic,116509.msg1079405.html#msg1079405).
### Changed
- Installation: panel menu, accessed through 'Ctrl + Win + R. Click' (which works globally on any script and panel, at any position), now also includes the script version number and a submenu to check and set auto-updates.
- UI: changed limits for Y-axis size.
- UI: improvements on dynamic colors handling for almost B&W art or with a lightly tinted by a single color.
- UI: improvements on dynamic colors handling related to K-means++ with OKLAB color space when using JSplitter v3.7.10+ or v4.1.0+ as JS host. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1078415.html#msg1078415).
- Helpers: support for long paths (>260 chars) in multiple internal file handling functions.
- Readmes: general cleanup.
- Readmes: readmes submenus are now renamed to 'Help' in all instances.
### Removed
### Fixed
- UI: added some missing settings for 'Share UI settings' feature.
- UI: small fixes for background blend color mode.
- UI: fixed art cycling glitch on background folder mode after using the mouse wheel.
- Auto-update: fix error including a file when enabling auto-updates if it was previously disabled.

## [1.3.0] - 2026-01-12
### Added
- UI: added background y-axis margin setting. It only applies when cropping is set to none. While using any other mode, it stretches the image instead. This setting can be directly changed using the mouse wheel + CTRL + ALT + SHIFT too. Note in all my scripts UI elements can be resized using the mouse wheel + CTRL + ALT. And background settings are always accessed also pressing SHIFT.
- UI: added background art mode cycling when using the mouse wheel + SHIFT. It will only cycle between art actually present for current track, omitting not found ones.
- UI: added new background setting for art crop: center (default), bottom, top.
- UI: added new background setting for art zoom, similar to the effect at Library-Tree-SMP (in that case is based on blur level).
- UI: added new background art mode 'Folder' which allows to display any image from a given folder path, like 'thumbs.js' SMP/JSplitter sample. Along this mode, added new cycle settings and file sorting (by name or date) to control how images are chosen. Images within folder can be cycled using the mouse wheel + SHIFT too. Note background settings are always accessed pressing SHIFT.
- UI: added new background setting to prefer placement of dark colors at the outer edge of the panel in bigradient color mode.
- UI: added new background setting for art reflection effects. Only available when crop setting is set to none.
- UI: added new background settings for basic art manipulation.
- UI: added blend color mode which mimics [Library-Tree-SMP](https://github.com/regorxxx/Library-Tree-SMP/), Biography blend theme. Requires art enabled.
- UI: added DUI/CUI color settings for background, which are applied on the color mode used.
### Changed
- UI: cleanup and rework of background submenu and its integration with other settings.
- UI: 'Folder' and 'Path' art modes on background now support TF expressions.
- UI: improvements on dynamic colors handling related to background color identification (mixing the art, color settings, etc.).
- Code cleanup and performance improvements for background code. In particular when art has been set to be invisible for exclusive art colors processing or set to none.
### Removed
### Fixed

## [1.2.0] - 2025-12-23
### Added
- UI: added new setting to background to skip following selection if follow now playing is active.
- UI: added new setting to background when using art to apply a special circular blur effect instead of an homogeneous blur.
### Changed
- UI: changed default background settings for a more cohesive experience along [Library-Tree-SMP](https://github.com/regorxxx/Library-Tree-SMP/), Biography and dark mode.
- UI: improvements on dynamic colors handling in some extreme cases with main and secondary colors being almost equal.
- UI: improvements to dynamic colors handling for background and server-color sources. Added warning when trying to activate both at the same time.
### Removed
### Fixed
- UI: dynamic colors not being reapplied when changing elements' styles immediately.
- UI: fixed color-server not replying when third party panels asked for color scheme.

## [1.1.1] - 2025-12-13
### Added
### Changed
### Removed
### Fixed
- UI: background not being updated on real time if dynamic colors were disabled, which lead to glitches on transparent panels.

## [1.1.0] - 2025-12-12
### Added
- UI: added negative variant of playback time left for seekbar mode at right button. i.e. -x:xx instead of x:xx.
### Changed
### Removed
### Fixed
- JSplitter: fixed compatibility bug with JSplitter (any version) due to improper constructor used on JS Host as reported [here](https://github.com/regorxxx/Infinity-Tools-SMP/pull/6) and [here](https://hydrogenaudio.org/index.php/topic,126743.msg1073615.html#msg1073615).

## [1.0.0] - 2025-11-29
### Added
- First release.
### Changed
### Removed
### Fixed

### Fixed

[Unreleased]: ../../compare/v2.2.0...HEAD
[2.2.0]: ../../compare/v2.1.0...v2.2.0
[2.1.0]: ../../compare/v2.0.1...v2.1.0
[2.0.1]: ../../compare/v2.0.0...v2.0.1
[2.0.0]: ../../compare/v1.3.0...v2.0.0
[1.3.0]: ../../compare/v1.2.0...v1.3.0
[1.2.0]: ../../compare/v1.1.1...v1.2.0
[1.1.1]: ../../compare/v1.1.0...v1.1.1
[1.1.0]: ../../compare/v1.0.0...v1.1.0
[1.0.0]: ../../compare/59f412d...v1.0.0