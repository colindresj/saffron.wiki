If you want to contribute or fork your own version, go right ahead. Look below if you plan to submit a pull request.

## Sass Modifications and Additions
1. Create a new topic branch; please don't commit to master
2. Make your changes or additions
3. Stay true to the coding style and add any mixins in their appropriate sub-directories
4. Run a build using `grunt` and `railsBuild` to make sure you're able to compile correctly
5. Push to your fork
6. Make sure you're not behind master; rebase where possible
7. Submit a pull request

## Gem Modifications and Additions
1. Create a new topic branch; please don't commit to master
2. Write tests for the changes you want to make. Run `rake` to see them fail
3. Make your changes or additions
4. Stay true to the coding style and add any additional documentation
4. Run `rake` to see your tests pass
5. Push to your fork
6. Make sure you're not behind master; rebase where possible
7. Submit a pull request

## Style Guide
* Two spaces over tabs
* No trailing white space
* Blank line at end of file
* Git commits should be in present tense
* Follow any other conventions you've noticed

### Sass
* Use double quotes
* Sass partials should be prefixed with an `_` and words separated with `-`
* Sass mixins should be camel cased
* Use Sass variables when it makes sense; avoid hardcoding amounts

### Ruby
* Use double quotes
* Use Aruba step definitions when possible

### Contributors
Big thanks to[@DeProdigy](https://github.com/deprodigy) for contributing mixins.

Thanks to [@willhoag](https://github.com/willhoag) for porting Saffron over to Stylus. Check out [Saffron-Stylus](https://github.com/willhoag/saffron-stylus).