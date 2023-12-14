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


# Fix any custom modifications

Notable changes:

- v2.10
  - things got moved into the Shimmie2 PHP namespace to avoid conflicting with external libraries. You'll probably want to add `namespace Shimmie2;` to the top of any `.php` files that you've added on top of the base install.
  - search functions got moved into a search class (eg `Image::find_images()` -> `Search::find_images()`)