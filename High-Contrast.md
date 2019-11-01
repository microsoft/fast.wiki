## Abstract

This specification defines the requirement for contributing to adding high contrast to FAST components.

## Status of this document

- [x] **Draft**
- [x] **In Progress**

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
**Adding link color to anchors**  
To make sure the anchors are set to the link color, we need to check for multiple media features. In addition to `-ms-high-contrast`, there is also `forced-colors`.

Use `highContrastLinkValue`, this will check for the media feature and use the correct system color.  
```ts
// Function used to to set link color base on 'forced-color'
export function applyHighContrastLinkValue(): string {
    return canUsedForcedColors() ? "LinkText !important" : "-ms-hotlight !important";
}
export const highContrastLinkValue: string = applyHighContrastLinkValue();
```  
Example:  
```ts
"a&": {
    [highContrastSelector]: {
        color: highContrastLinkValue,
        fill: highContrastLinkValue,
    },
},
```

### Windows high contrast system color  
Default theme in high contrast black and white

[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572535994/highContrast_examples/HCTheme_black_sqfwrp.jpg]][[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572535994/highContrast_examples/HCTheme_white_vwonzg.jpg]]

### Common patterns  
There are common color scenarios between components, you can use the common pattern presets that have combinations of foreground, background, and border set to a system color.  
One thing to note, the foreground, background, and border, among the presets have similar colors, the difference is the system-color keywords, like `Text` and `Button Text`, or `Window` and `ButtonFace`.

| __Name__ |Foreground|Background|Border| __Example - black theme__ |
|---|:---:|:---:|:---:|:---:|
|`highContrastStealth`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastStealth_akc3vh.jpg]]|
|`highContrastOutline`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastOutline_i0ecfs.jpg]]|
|`highContrastAccent`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastAccent_uaefal.jpg]]|
|`highContrastSelected`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537808/highContrast_examples/highContrastSelected_ewtpiy.jpg]]|
|`highContrastSelectedOutline`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedOutline_lyp2xn.jpg]]|
|`highContrastDoubleFocus`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDoubleFocus_hf0sgt.jpg]]|
|`highContrastOutlineFocus`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537808/highContrast_examples/highContrastOutlineFocus_whsidi.jpg]]|
|`highContrastBorder`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBorder_cjbhmq.jpg]]|
|`highContrastBorderColor`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBorderColor_izbwnd.jpg]]|
|`highContrastTextForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastTextForeground_anbmjm.jpg]]|
|`highContrastForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastForeground_hn1gsg.jpg]]|
|`highContrastSelectedForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedForeground_ghq10d.jpg]]|
|`highContrastHighlightForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightForeground_hyqzyd.jpg]]|
|`highContrastColorBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastColorBackground_fqi4yv.jpg]]|
|`highContrastBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-ButtonText_oemqvf.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastBackground_qd5ah1.jpg]]|
|`highContrastButtonBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastButtonBackground_anq3rf.jpg]]|
|`highContrastSelectedBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537809/highContrast_examples/highContrastSelectedBackground_uvpr7b.jpg]]|
|`highContrastHighlightBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightBackground_zocmsx.jpg]]|
|`highContrastButtonColorIndicator`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastButtonColorIndicator_yclwnh.jpg]]|
|`highContrastHighlightColorIndicator`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Highlight_i4i6qn.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastHighlightColorIndicator_iumxnt.jpg]]|
|`highContrastDisabled`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Disabled_clii1w.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabled_ugcubs.jpg]]|
|`highContrastDisabledBorder`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Disabled_clii1w.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Background_zsgh3i.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Disabled_clii1w.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledBorder_nl9r0q.jpg]]|
|`highContrastDisabledForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Disabled_clii1w.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledForeground_g37ij0.jpg]]|
|`highContrastDisabledBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Disabled_clii1w.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537810/highContrast_examples/highContrastDisabledBackground_vpqxrf.jpg]]|
|`highContrastLinkOutline`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Hyperlink_rkdm9j.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Hyperlink_rkdm9j.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastLinkOutline_t8ppy7.jpg]]|
|`highContrastLinkForeground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Hyperlink_rkdm9j.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537807/highContrast_examples/highContrastLinkForeground_nmilvb.jpg]]|
|`highContrastLinkBackground`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Hyperlink_rkdm9j.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastLinkBackground_ye6hft.jpg]]|
|`highContrastLinkBorder`|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572560603/highContrast_examples/themeBlack-None_wdxnkd.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572559927/highContrast_examples/themeBlack-Hyperlink_rkdm9j.png]]|[[https://res.cloudinary.com/dm4izfqmy/image/upload/v1572537811/highContrast_examples/highContrastLinkBorder_dm16jh.jpg]]|
