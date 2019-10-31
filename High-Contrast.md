## Abstract

This specification defines the requirement for contributing to adding high contrast to FAST components.

## Status of this document

- [x] **Draft**

## Background

Edge supports Windows high contrast theming. In order for the components to be affected by the themes, high contrast media features will need to be added to a style selector, along with setting the attribute's color value to a high contrast system color.

## Definition

### Media feature
The media feature is used to detect high contrast mode. The media feature we are using is `-ms-high-contrast: active`. We've created a `const` for the media feature.
```ts
export const highContrastSelector: string = "@media (-ms-high-contrast: active)";
```
Example:
```ts
callToAction__primary: {
    [highContrastSelector]: {
        background: "ButtonFace",
        color: "ButtonText",
    }
}
```

### High contrast system color
When the media feature is active, authors should use the system-color keywords as color values in properties.
* `WindowText` - Text in application content or documents.
* `LinkText`/`-ms-hotlight` - Text in non-active, non-visited, active, visited links.
* `GrayText` - Disabled text.
* `HighlightText` - Text of item(s) selected in a control.
* `Highlight` - Background of item(s) selected in a control.
* `ButtonText` - Text on push buttons.
* `ButtonFace` - The face background color for push buttons.
* `Window` - Background of application content or documents.

Example:

[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastAccent_uaefal.jpg]]
```ts
button__primary: {
    [highContrastSelector]: {
        background: "Highlight",
        border-color: "Highlight",
        color: "HighlightText",
    },
}
```

### Windows high contrast system color
Default theme in high contrast black and white

[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572535994/highContrast_examples/HCTheme_black_sqfwrp.jpg]][[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572535994/highContrast_examples/HCTheme_white_vwonzg.jpg]]

### Common patterns
There are common color scenarios between components, to help with having to re-write multiple times, you can use the common pattern presets.

| __Name__ |  | __Example - black theme__ |
|---|---|:---:|
|`highContrastStealth`|Removes backplate and borders, sets foreground to `ButtonText`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastStealth_akc3vh.jpg]]|
|`highContrastOutline`|Removes backplate, sets foreground to `ButtonText` and background to `ButtonFace`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastOutline_i0ecfs.jpg]]|
|`highContrastAccent`|Removes backplate, sets foreground to `HighlightText` and background to `Highlight`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastAccent_uaefal.jpg]]|
|`highContrastSelected`|Sets background to `Highlight` and foreground to `HighlightText`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537808/highContrast_examples/highContrastSelected_ewtpiy.jpg]]|
|`highContrastSelectedOutline`|Sets foreground and border to `Highlight`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedOutline_lyp2xn.jpg]]|
|`highContrastDoubleFocus`|Sets double borders for keyboard focus. Outer border is `ButtonText` and inner border is `ButtonFace`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDoubleFocus_hf0sgt.jpg]]|
|`highContrastOutlineFocus`|Sets focus border to 4px for keyboard focus. Borders are set to `ButtonText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537808/highContrast_examples/highContrastOutlineFocus_whsidi.jpg]]|
|`highContrastBorder`|Sets border to `WindowText`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBorder_cjbhmq.jpg]]|
|`highContrastBorderColor`|Sets border to `ButtonText`. This only effects border-color.|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBorderColor_izbwnd.jpg]]|
|`highContrastTextForeground`|Sets foreground and glyph to `WindowText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastTextForeground_anbmjm.jpg]]|
|`highContrastForeground`|Sets foreground and glyph to  `ButtonText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastForeground_hn1gsg.jpg]]|
|`highContrastSelectedForeground`|Sets foreground and glyph to  `HighlightText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedForeground_ghq10d.jpg]]|
|`highContrastHighlightForeground`|Sets foreground and glyph to  `Highlight` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightForeground_hyqzyd.jpg]]|
|`highContrastColorBackground`|Sets background to `Window` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastColorBackground_fqi4yv.jpg]]|
|`highContrastBackground`|Sets background to `ButtonText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBackground_qd5ah1.jpg]]|
|`highContrastButtonBackground`|Sets background to `ButtonFace` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastButtonBackground_anq3rf.jpg]]|
|`highContrastSelectedBackground`|Sets background to `HighlightText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedBackground_uvpr7b.jpg]]|
|`highContrastHighlightBackground`|Sets background to `Highlight` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightBackground_zocmsx.jpg]]|
|`highContrastButtonColorIndicator`|Sets background to `ButtonFace` and border to `HighlightText`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastButtonColorIndicator_yclwnh.jpg]]|
|`highContrastHighlightColorIndicator`|Sets background to `Highlight` and border to `HighlightText`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightColorIndicator_iumxnt.jpg]]|
|`highContrastDisabled`|Sets a borderless component, with a background, to `GrayText` color. |[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabled_ugcubs.jpg]]|
|`highContrastDisabledBorder`|Sets component with a border, to `GrayText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledBorder_nl9r0q.jpg]]|
|`highContrastDisabledForeground`|Sets foreground and glyph to `GrayText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledForeground_g37ij0.jpg]]|
|`highContrastDisabledBackground`|Sets background to `GrayText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledBackground_vpqxrf.jpg]]|
|`highContrastLinkOutline`|Sets component with a border, to `LinkText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastLinkOutline_t8ppy7.jpg]]|
|`highContrastLinkForeground`|Sets foreground and glyph to `LinkText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastLinkForeground_nmilvb.jpg]]|
|`highContrastLinkBackground`|Sets background to be `LinkText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastLinkBackground_ye6hft.jpg]]|
|`highContrastLinkBorder`|Sets box-shadow border to `LinkText` color|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastLinkBorder_dm16jh.jpg]]|
