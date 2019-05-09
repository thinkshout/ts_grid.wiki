## Background Images

This project is using the
[Picture Background Formatter](https://bit.ly/2tCViOp)
module, which is a much simpler and easier to implement approach.

If an inline image is needed, particularly for mobile versions, use the Twig
Tweak module to add the image via the `drupal_entity()` function in the
template. Example:

```
{% set imageId = node.field_hero_image.target_id %}

<div class="mobile-inline-image">
  {{ drupal_entity('media', imageId, 'heroes') }}
</div>
```