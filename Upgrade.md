# Get the new code

## From Git

If you got shimmie from `git`, then `git pull` should fetch the latest code
(`git checkout main` then `git pull` if you're on an old non-main branch).

Once the new Shimmie code is ready, you'll need to make sure all the
dependencies are in place and up-to-date via `composer install`.


## From .zip

If you got shimmie from one of the .zip downloads, you'll need to download
new code, extract it, then copy across the `data` folder from the old install
into the new one.


# Update database schema

This should be automatic - next time the site is loaded, it'll see that the
current schema is out of date, and will update it.


# Check for any breaking changes

Release notes on https://github.com/shish/shimmie2/releases should include notes on any major changes

## Upcoming breaking changes in 2.12

* Dropped features
  * No more support for PHP 8.1
  * Removed the half-implemented Hellban system - it didn't work reliably, and it made other things worse - if anybody _really_ wants this, feel free to open a feature request
* Configuration
  * `SPEED_HAX` system config is removed; the various things it enabled are now "advanced" Board Config settings
  * `STATSD_HOST` system config is removed, statsd is configured with regular Board Config settings
  * Avatar support is no longer built-in to `User`, we now have multiple avatar providers to choose from
* Development
  * Total re-organisation of files in `core/` to have one file per PHP class - it's not quite PSR-4 (the whole app is a single namespace spread across many folders), but it's going in that direction
  * Total overhaul of the Board Config / User Config pages - settings should now all be defined in `config.php` files
  * Major overhaul of the Permission system - permissions should now be defined in `permissions.php` files
  * Removed `global $user_config;` and `UserConfig::get_for_user($id);` -- use `$user->get_config();` instead
  * Removed `SCORE_LOG_*` constants in favour of the `Shimmie2\LogLevel` enum
  * `Extension` / `ExtensionInfo` / etc classes are now grouped by `const KEY = "extension_id";` instead of by class name
* Load balancing
  * Algorithm changed from `Flexihash` (because that library hasn't been updated in years, and isn't php8.4 compatible) to Weighted Rendezvous Hashing (Which is much simpler, better at balancing, and almost as fast)
* Themes
  * Lots of places switched from string-concatenation to MicroHTML. If you have custom themes, they may need updating - the quick and dirty way is to wrap your HTML strings in `rawHTML(...)`
  * Theme overrides changed from `CustomFooTheme` to `MyThemeFooTheme` (eg the danbooru2 override for `FooTheme` is `Danbooru2FooTheme`)
  * Common elements (thumbnail, paginator) moved from Themelet to `CommonElementsTheme`, which can be overridden in the normal way, with `MyThemeCommonElementsTheme`
  * Each theme's custom `Page` should now be named `MyThemePage` and inherit from `Page`