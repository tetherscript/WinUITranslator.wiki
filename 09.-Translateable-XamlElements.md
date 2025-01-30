### Set the detectable xaml element and property types

We can't know all the possible element types and properties to scan for, especially with third-party or custom controls. So you need to specify which elements can be detected during a scan.

This is stored in the `\Translator\XamlElement.json`. You can edit this file.

### `\Translator\XamlElement.json`

Note: When using a `.xaml` reference like `xmlns:ctWuiControls="using:CommunityToolkit.WinUI.Controls"` for `<ctWuiControls:SettingsExpander...>`, enter it as shown on the first element below.

```json
{
  "using:CommunityToolkit.WinUI.Controls:SettingsExpander": [
    "Header"
  ],
  "Button": [
    "Content"
  ],
  "TextBlock": [
    "Text"
  ],
  "CheckBox": [
    "Content"
  ],
  "ToggleSwitch": [
    "Header",
    "OffContent",
    "OnContent"
  ],
  "RadioButtons": [
    "Header"
  ],
  "RadioButton": [
    "Content"
  ],
  "ToggleButton": [
    "Content"
  ]
}
```