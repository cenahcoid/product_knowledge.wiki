# Button and Anchor Button
All button can be expressed by `<a>` tag or `<button>` tag with its corresponding class depends on the requirements. But the `disabled property` only activated while using `<button>` tag.

## Icon
All icons are using Font Awesome version 4.7.1. Please make sure the icon position on each button are correct.

### Icon Before Text inside Button
All icon should be left side from button text, or just before text on button.
Example:
```html
<a  href="<?=base_url()?>" class="btn>
  <i class="fa fa-chevron-left"></i>
  Kembali
</a>
```

### Icon After Text Inside Button
The icon with right position only occured for sub module:

1. On `Baru` sub module the submit button should texted `Simpan` and folowing by `fa fa-save` icon class.

Example:
```html
<button type="submit" class="btn btn-primary icon-submit">
  Simpan <i class="fa fa-save icon-submit"></i>
</button>
```

2. On `Edit` sub module the submit button should texted `Simpan Perubahan` and folowing by `fa fa-save` icon class.
```html
<button type="submit" class="btn btn-primary icon-submit">
  Simpan Perubahan <i class="fa fa-save icon-submit"></i>
</button>
```

Back to [UI](https://github.com/cenahcoid/product_knowledge/wiki/Convention:-UI)