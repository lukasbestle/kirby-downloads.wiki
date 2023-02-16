Before using the plugin, please set appropriate options in `site/config/config.php`:

```php
<?php

return [
  'lukasbestle.downloads' => [
    // Path to the page where all downloads are stored;
    // REQUIRED
    'path' => 'downloads',

    // Associative array of fields that can be used as filters in
    // the block with field name and label (optionally localized);
    // defaults to none (only manual selection of files)
    'fields' => null, // e.g. `['content.product' => 'Relevant product']`

    // File template of the download files inside the `path`;
    // defaults to any template
    'template' => null, // e.g. `'download'`
  ]
];
```

## `path` and `template` options

These options control which files can be selected and/or filtered as downloads in any Downloads block throughout the site.

## `fields` option

This option allows you to define which fields can be used as filters both inside the block and in the frontend user interface.

The key of each element is a [Kirby query](https://getkirby.com/docs/guide/blueprints/query-language) that operates on each `File` object. E.g. you can use `content.product` to access a content field, `extension` to call a file method directly or even `content.tags.split(",")` to use field methods.

The value of each element is the label that will be used in the Panel and in the frontend user interface. It can either be a string like `'Relevant product'` or an array with translations for different languages like:

```php
[
  'en' => 'Relevant product',
  'de' => 'Relevantes Produkt'
]
```

If the `fields` option is not set at all, filters are completely disabled. It is still possible to use the block with manual file selection and frontend search. This mode can be useful if your downloads don't have elaborate metadata.

## Initial setup

To use the plugin, you need to [enable the block and add styling](Initial-setup).
