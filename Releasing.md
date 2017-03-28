Steps on how to produce a .zip or .tar.gz file for a 'release':

- Checkout master branch
- Download and install composer
- Run "composer install --no-dev"
- Run "composer.phar dumpautoload -o"
- Remove:
    - Development related: .git/ folder, test/ folder, .gitignore, .travis.yml, .scrutinizer.yml
    - Eclipse related: .buildpath, .project
    - Composer related: composer.phar, composer.json, composer.lock
- Create folders: images, thumbs, data
- Zip/Compress





