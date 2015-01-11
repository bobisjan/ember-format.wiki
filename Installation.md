# Installation

Install this Ember add-on by running following command from the project's root folder.

```sh
ember install:addon ember-format
```

# Setup application's locale

Each supported locale needs two files to be present in the `app/locales`:

1. `locale-cldr.js` - subset of CLDR data (provided by this add-on),
2. `locale.js` - definition of localised messages and custom formats.

For example files, visit [locales](https://github.com/bobisjan/ember-format/tree/master/tests/dummy/app/locales) folder in the `dummy` application.

## Generate locale files

This add-on comes with predefined blueprint for generating locales.

```sh
ember generate locale en
```

## Default locale

Add `LOCALE` into the application's configuration file.

```js
// config/environment.js
APP: {
  LOCALE: 'en'
}
```