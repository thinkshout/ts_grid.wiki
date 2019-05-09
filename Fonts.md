## Fonts (ToDo: Add project fonts here)

We are using three custom fonts under one umbrella font called Halyard:

1. Halyard Display
2. Halyard Micro
3. Halyard Text

They are TypeKit fonts and can be downloaded via Creative Suite. You can
implement them using the custom mixin below.

### Font mixin (ToDo: Add project fonts here)

This mixin takes three arguments, only one of which is required:

1. **\$family**: either `display`, `micro` or `text` (required)
2. **\$weight**: `normal` (default). All three family options have the following
   possible weight assignments: `black`, `bold`, `semibold`, `regular` and `italic`.
3. **\$style**: either `normal` (default) or `italic`.

If other fonts are represented in the design, check in with the designer first.

Here are a few examples of how to use this mixin:

```
// Font: Halyard Micro, Semibold, Normal
h1 {
    @include font(micro, semibold);
}

// Font: Halyard Text Italic, Italic
i {
    @include font(text, italic, italic);
}


```