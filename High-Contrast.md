## Abstract

This specification defines the requirement for contributing to adding high contrast to FAST components.

## Status of this document

- [x] **Draft**

## Background

Edge supports Windows high contrast theming. In order for the components to be affected by the themes, high contrast media features will need to be added to a style selector, along with setting the attribute's color value to a high contrast system color.

## Definition

### Media feature
Use to detect high contrast mode.
The current media feature standard we are using is `-ms-high-contrast: active`.

### High contrast system color
Colors used to set an attribute's color value.
* WindowText - sets the property to the Text color
* LinkText - sets the property to the Hyperlink color
* GrayText - sets the property to Disabled color
* HighlightText - sets the property to Select text color
* Highlight - sets the property to Select background color
* ButtonText - sets the property to Button text color
* ButtonFace - sets the property to Button background color
* Window - sets the property to Background color

### Common patterns

| __Name__ | __Elements set__ | __Example__ |
|---|---|---|
|highContrastStealth|Removes backplate and borders, sets foreground to 'ButtonText'||
|highContrastOutline|Removes backplate, sets foreground to 'ButtonText' and background to 'ButtonFace'||
|highContrastAccent|Removes backplate, sets foreground to 'HighlightText' and background to 'Highlight'||
|highContrastSelected|Sets background to 'Highlight' and foreground to 'HighlightText'||
|highContrastSelectedOutline|Sets foreground and border to 'Highlight'||
|highContrastDoubleFocus|Sets double border for keyboard focus||
|highContrastOutlineFocus|Sets focus border to 4px for keyboard focus||
|highContrastBorder|Sets border to 'WindowText'||
|highContrastBorderColor|Sets border to 'ButtonText'. This only effects border-color.||
|highContrastTextForeground|Sets foreground and glyph to 'WindowText' color||
|highContrastForeground|Sets foreground and glyph to  'ButtonText' color||
|highContrastSelectedForeground|Sets foreground and glyph to  'HighlightText' color||
|highContrastHighlightForeground|Sets foreground and glyph to  'Highlight' color||
|highContrastColorBackground|Sets background to 'Window' color||
|highContrastBackground|Sets background to 'ButtonText' color||
|highContrastButtonBackground|Sets background to 'ButtonFace' color||
|highContrastSelectedBackground|Sets background to 'HighlightText' color||
|highContrastHighlightBackground|Sets background to 'Highlight' color||
|highContrastButtonColorIndicator|Sets background to 'ButtonFace' and border to 'HighlightText'||
|highContrastHighlightColorIndicator|Sets background to 'Highlight' and border to 'HighlightText'||
|highContrastDisabled|Sets a borderless component, with a background, to 'GrayText' color. ||
|highContrastDisabledBorder|Sets component with a border, to 'GrayText' color||
|highContrastDisabledForeground|Sets foreground and glyph to 'GrayText' color||
|highContrastDisabledBackground|Sets background to 'GrayText' color||
|highContrastLinkOutline|Sets component with a border, to 'LinkText' color||
|highContrastLinkForeground|Sets foreground and glyph to 'LinkText' color||
|highContrastLinkBackground|Sets background to be 'LinkText' color||
|highContrastLinkBorder|Sets box-shadow border to 'LinkText' color||
