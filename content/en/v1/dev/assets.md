---
title: Building JavaScript and CSS Files
menu:
    main:
        parent: Contributing to Kanboard
aliases:
    - /en/latest/developer_guide/assets.html
---

Stylesheet and JavaScript files are merged and minified.

- Original CSS files are stored in `assets/css/src/*.css`.
- Original JavaScript files are stored in `assets/js/src/*.js`.

## Requirements

- PHP
- [Composer](https://getcomposer.org/)
- Local checkout of the Git repository

The minifier is a Composer development dependency. Since Kanboard 1.2.60, it is no longer bundled in the `libs` folder.

## Instructions

### Build All Assets

```bash
make assets
```

This command installs the development dependencies, builds the stylesheets and the JavaScript, and then runs `composer install --no-dev` to restore the `vendor` folder that is committed in the repository.

### Build JavaScript or Stylesheets Only

Install the development dependencies first:

```bash
composer install
```

Then build the files:

```bash
./cli js
./cli css
```

Run `composer install --no-dev` afterwards so that no development dependencies are committed in the `vendor` folder.

{{< hint type="info" >}}
Building assets is not possible from Kanboard's archive. You must clone the repository.
{{</ hint >}}
