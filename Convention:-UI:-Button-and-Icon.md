# Button and Anchor Button
All button can be expressed by `<a>` tag or `<button>` tag with its corresponding class depends on the requirements. But the `disabled property` only activated while using `<button>` tag.

## Button Position
Button position must be in the proper position so the user doesn't confused about the button position.

### Back button
Back button position have to on the left edge on second level top bar. And the back button should have icon `fa fa-chevron-left` with class `btn-default` or default button grey color.

![Back Button](https://user-images.githubusercontent.com/90173920/178499140-adb2b551-08fb-4069-a9ae-99ae6973f15b.png)

### Filter button
Filter button position have to on the right edge after filter criteria(s) if exist. And the filter button should have icon `fa fa-filter icon-submit` class. And for button class should contain `btn-info` or info button blue color.

![Filter Button Icon Only](https://user-images.githubusercontent.com/90173920/178499693-d2bab88c-dcbd-4751-ba49-b813e328c58d.png)
![Filter Button](https://user-images.githubusercontent.com/90173920/178499933-ed19e0d4-fb7f-4378-8118-c288945fe95e.png)

### Download button
Filter button position have to on the just left before filter button. And the download button should have icon `fa fa-download icon-submit` class. And for button class should contain `btn-warning` or warning button yellow color.

# Icon
All icons are using Font Awesome version 4.7.1. Please make sure the icon position on each button are correct.

## Icon Before Text inside A Button
All icon should be left side from button text, or just before text on button.

Example:
```html
<a  href="<?=base_url()?>" class="btn>
  <i class="fa fa-chevron-left"></i>
  Kembali
</a>
```

![Default button with icon example 1](https://user-images.githubusercontent.com/90173920/178500654-64118227-3cc3-4e49-abdb-4d450d5caf7a.png)
![Default button with icon example 2](https://user-images.githubusercontent.com/90173920/178500679-ddaddbdb-41be-4475-a497-5ec364f041af.png)


## Icon After Text Inside A Button
The icon with right position only occurred on this sub module:

1. `Baru` sub module the submit button should texted `Simpan` and folowing by `fa fa-save` icon class.

Example:
```html
<button type="submit" class="btn btn-primary icon-submit">
  Simpan <i class="fa fa-save icon-submit"></i>
</button>
```
![Simpan Button Example](https://user-images.githubusercontent.com/90173920/178498065-faa93f8c-bc4e-4ac7-8bc4-bba02edb1073.png)


2. `Edit` sub module the submit button should texted `Simpan Perubahan` and folowing by `fa fa-save` icon class.
```html
<button type="submit" class="btn btn-primary icon-submit">
  Simpan Perubahan <i class="fa fa-save icon-submit"></i>
</button>
```
![Simpan Perubahan Button](https://user-images.githubusercontent.com/90173920/178498785-a64a1a86-b7fd-4a9a-b039-d6081bc78be8.png)


Back to [UI](https://github.com/cenahcoid/product_knowledge/wiki/Convention:-UI)