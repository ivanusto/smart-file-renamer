=== Smart File Renamer ===
Contributors: ivanusto
Tags: upload, files, rename, special characters, seo
Requires at least: 5.0
Tested up to: 7.2
Stable tag: 1.3.1
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Automatically renames uploaded files containing accents and special characters to improve SEO and maintain consistency.

== Description ==

Smart File Renamer is a WordPress plugin that automatically sanitizes uploaded file names into clean, SEO-friendly slugs. It uses WordPress's built-in `remove_accents()` to transliterate over 200 Latin diacritics to their ASCII equivalents, then strips remaining special characters and normalizes separators.

= Key Features =

* Transliterates Latin accented characters (200+) using WordPress core
* Normalizes spaces and underscores to hyphens
* Strips all remaining non-ASCII characters
* Converts file names to lowercase
* Collapses consecutive hyphens
* Safe fallback name when the entire file name is stripped
* Optional date prefix (YYYY-MM-DD) for chronological file organization
* Optional time-based file names (YYYY-MM-DD-HHMMSS) for every upload, with the original name kept as the media library title
* Simple settings interface under Settings → File Renamer
* Traditional Chinese (zh_TW) translation bundled

= Use Cases =

* Multilingual websites uploading files with accented names
* Media-heavy websites requiring consistent slug-style naming
* Educational institutions and international businesses

This plugin's functionality is also integrated into Omni Webmaster & SEO Suite, an all-in-one webmaster toolkit by the same author available on WordPress.org: https://wordpress.org/plugins/omni-webmaster-seo-suite/. Do not run both at once; the suite automatically yields to this standalone plugin to avoid renaming files twice.

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/smart-file-renamer`, or install directly through the WordPress plugins screen.
2. Activate the plugin through the **Plugins** screen in WordPress.
3. Go to **Settings → File Renamer** to configure the plugin.

== Frequently Asked Questions ==

= What happens to existing files? =

The plugin only affects new uploads. Existing files will not be renamed.

= What happens if the file name becomes empty after sanitization? =

The plugin generates a safe fallback name using the current Unix timestamp (e.g. `file-1718000000.jpg`).

= Does it support CJK (Chinese, Japanese, Korean) characters? =

CJK characters are stripped from the file name since there is no standard ASCII transliteration. What is left over depends on the rest of the name, so results are uneven: `today-news.jpg` keeps a readable name, `news2026.jpg` comes back as `2026.jpg`, and a name that is nothing but CJK falls back to a timestamp. If you would rather every upload get the same predictable name, enable **Time-Based File Names**.

= What is the difference between the date prefix and time-based file names? =

The date prefix keeps the sanitized name and puts today's date in front of it (`2026-09-04-today-news.jpg`). Time-based file names replace the name entirely with the moment of upload (`2026-09-04-153012.jpg`), so the result is identical for every file regardless of what it was called. When time-based names are on, the date prefix is not applied on top - the name already starts with the date.

= If the file name is replaced, how do I find my images again? =

By their original name. The media library title still holds the name the file was uploaded under - `今日快訊.jpg` is stored as `2026-09-04-153012.jpg` but stays titled `今日快訊` - and the media library search box searches titles. WordPress sets that title from the uploaded name in both of its upload paths; since 1.3.0 the plugin also guards the fallback the REST API uses, so a renamed upload is never left titled after the file on disk.

= Can I customize the renaming format? =

You can enable or disable the date prefix. Additional format options may be added in future releases.

== Screenshots ==

1. Plugin settings page

== Changelog ==

= 1.3.1 =
* Tested against WordPress 7.2. In 7.2 the media library grid, the Add New Media File page and every media modal also upload through the REST create, sideload and finalize steps. Renaming was checked on all of them, with and without client-side processing: the date prefix is applied once and sub-sizes keep the stored base name.

= 1.3.0 =
* New: **Time-Based File Names** option. Every uploaded file is stored as its upload time, `2026-09-04-153012.jpg`, whatever it was called before. The previous rules only produced a timestamp when sanitization emptied the name completely, so a set of CJK uploads came out inconsistent: `今日快訊.jpg` became `file-1757000000.jpg` while `今日快訊2026.jpg` became `2026.jpg`. The time is read in the site's own time zone, so a file uploaded at 00:30 in Taipei carries that day's date rather than the UTC day before it. Off by default; the option sits above the date prefix under Settings → File Renamer.
* The media library title still holds the name the file was uploaded under, so files stay searchable by their original name even when nothing of it survives in the file name. WordPress already does this in both upload paths (`media_handle_upload()` reads `$_FILES` before the renaming filter runs, and the REST controller keeps the submitted name), and the plugin now also covers the fallback in `WP_REST_Attachments_Controller::create_item()` that titles an attachment after the stored file. A title typed by a person, or read out of the image's IPTC metadata, is never touched.
* Fixed: the settings page was always in English, whatever language the site ran in. The plugin declared a text domain but shipped no translations and never called `load_plugin_textdomain()`; WordPress loads translations by itself only for plugins hosted on translate.wordpress.org, which this one is not. A Traditional Chinese (zh_TW) translation is now bundled in `/languages` and loaded on `init`.
* The date prefix option now carries the same kind of explanatory text as the time-based naming option, including a note that it is ignored while time-based names are on.
* Fixed: the date prefix used the UTC date, so on a site ahead of UTC every upload made before the offset (00:00 to 08:00 in Taipei) was stamped with the previous day. It now reads the site's own time zone through `current_time()`, like the time-based naming option.

= 1.2.3 =
* Fixed: WordPress 7.1 renamed every sub-size twice. Its client-side media processing generates sub-sizes in the browser and posts them back one at a time to `/wp/v2/media/{id}/sideload`, along with companion files such as the HEIC original of a converted photo or the video an animated GIF becomes. Those go through the same upload prefilter as a normal upload, but the name the browser sends is already derived from the stored base name, so the date prefix was applied a second time: `photo-150x150.jpg` was stored as `2026-08-20-2026-08-20-photo-150x150-1.jpg`. The trailing `-1` came with it, because a name that no longer begins with the attachment's base name stops core's `filter_wp_unique_filename()` from stripping the collision suffix. Sideloaded files are now left alone.
* Sites with the date prefix option disabled were unaffected: the remaining rules are idempotent, so a name that has already been normalized comes back unchanged.
* Tested against WordPress 7.1.

= 1.2.2 =
* Fixed: renaming was hooked to the global `sanitize_file_name` filter, which WordPress, themes, and plugins run over every string they treat as a file name, not just uploads. Generated cache files came back altered (underscores turned into hyphens, non-Latin characters stripped entirely), so any code that writes a file under one name and reads it back under another silently failed. On one site this surfaced as the theme's header and main menu rendering nothing at all.
* Renaming now runs on `wp_handle_upload_prefilter` and `wp_handle_sideload_prefilter`, so only files that are genuinely being uploaded or sideloaded are touched. The renaming rules and the date prefix option are unchanged.

= 1.2.1 =
* Settings are no longer deleted on plugin deactivation; cleanup now happens only when the plugin is uninstalled (new uninstall.php).
* Fixed broken Plugin URI / Author URI links in the plugin header (wrong GitHub username).
* Updated license metadata in readme.txt to GPLv2 or later to match the plugin header and bundled LICENSE.
* Noted the Omni Webmaster & SEO Suite integration (now live on WordPress.org) in the readme.

= 1.2.0 =
* Code optimization: convert file extensions to lowercase during sanitization to avoid server/browser path mismatches on case-sensitive OS environments.
* Enforced singleton typed properties for PHP 7.4+ type safety.
* Added default English and Traditional Chinese README files.

= 1.1.0 =
* Replaced custom character map with WordPress built-in `remove_accents()` (200+ Latin diacritics)
* Added safe fallback name when file name is fully stripped
* Fixed trailing-dot bug when uploading files without an extension
* Added underscore-to-hyphen normalization
* Added `sanitize_callback` to `register_setting()` for proper input validation
* Refactored to singleton pattern; removed global variable
* Bumped minimum PHP requirement to 7.4

= 1.0.0 =
* Initial release
* Basic file renaming functionality
* Settings page with date prefix option

== Upgrade Notice ==

= 1.3.0 =
Adds an optional time-based file naming mode and a bundled Traditional Chinese translation. Existing behaviour is unchanged until you enable the new option. No database changes required.

= 1.1.0 =
Improved transliteration, edge-case fixes, and code quality improvements. No database changes required.

== License ==

This plugin is released under the GNU General Public License v2.0 or later.
See: https://www.gnu.org/licenses/gpl-2.0.html
