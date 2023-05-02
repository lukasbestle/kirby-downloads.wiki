The Downloads Block plugin comes with a default block snippet for rendering the block on your site.

If you want to customize the generated HTML, please copy the default snippet from `/site/plugins/downloads/src/config/snippets/blocks/downloads.php` to `/site/snippets/blocks/downloads.php`. Kirby will automatically pick up your custom snippet and use it instead of the plugin default.

## Reset button

The default block snippet does not include a button to reset to the full unfiltered list because such buttons are often confused with submit buttons. If your custom snippet benefits from such a button, you can add one that only activates with filters like this:

```php
<?php if ($block->hasActiveForm() === true): ?>
<a href="<?= $block->parent()->url() ?>">Reset</a>
<?php endif ?>
```
