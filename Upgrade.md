# Check for any breaking changes

Release notes on https://github.com/shish/shimmie2/releases should include notes on any major changes

# Get the new code

## From Git

Either one of:
* `git checkout branch-2.11 && git pull` -- pull the latest stable code
* `git checkout main && git pull` -- pull the latest in-development code

Once the new Shimmie code is ready, you'll need to make sure all the
dependencies are in place and up-to-date via `composer install`.


## From .zip

* download the new .zip
* extract it
* copy the `data` folder across from the old install into the new one


# Update database schema

This should be automatic - next time the site is loaded, it'll see that the
current schema is out of date, and will update it.

# Incoming Breaking Changes in the dev branch

* `data-*` attributes on the `<body>` tag (eg `data-userclass`) have been moved to the `<html>` tag (aka `:root` in CSS), so that they can be accessed from `init.js` scripts
* Big rework of the Exception hierarchy, getting rid of a bunch of per-extension Exceptions and using the more generic UserError (Displayed to the end-user) / ServerError (Logged in the server error logs) subclasses
* In DataHandler extensions, create_thumb now returns `void` - throw an exception if things aren't working
* `onclick` handlers removed in favour of elements having IDs and then JS hooking into those, to work with a stricter Content-Security-Policy