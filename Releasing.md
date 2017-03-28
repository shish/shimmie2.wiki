Steps on how to produce a .zip or .tar.gz file for a 'release':

1. Checkout master branch.
2. Download and install [Composer](https://getcomposer.org).
3. Run: ```composer install --no-dev```
4. Run: ```composer dumpautoload -o```
5. Remove:
    - Development related: .git/, tests/, .gitignore, .travis.yml, .scrutinizer.yml
    - Eclipse related: .buildpath, .project
    - Composer related: composer.phar, composer.json, composer.lock
6. Create folders: images, thumbs, data
7. Zip/Compress





