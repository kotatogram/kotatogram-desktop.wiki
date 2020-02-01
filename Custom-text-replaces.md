[![Russia](https://user-images.githubusercontent.com/2903496/73591625-0b4bf580-4502-11ea-9992-dbfb951dfb75.png) На русском](https://github.com/kotatogram/kotatogram-desktop/wiki/%D0%A1%D0%B2%D0%BE%D0%B8-%D0%B0%D0%B2%D1%82%D0%BE%D0%B7%D0%B0%D0%BC%D0%B5%D0%BD%D1%8B-%D1%82%D0%B5%D0%BA%D1%81%D1%82%D0%B0)

**Custom text replaces** is the JSON settings feature that allows you to set your own text replaces, such as `:shrug:` to `¯\_(ツ)_/¯`. Feature has been added in Kotatogram 1.1.6.

> **Note:** this feature works only when "Replace emoji" option is enabled (Settings > Chat Settings). An option to disable only default replaces but not custom, is considered but not done yet.

## How to use this option
Add or find "replaces" option, it should be an array. To add a replace, you should add a subarray, where first item is text that you are typing, and second is the result of replacement.

## Examples

### Empty example
```json
{
  "replaces": []
}
```

### One replacement
This will add replacement from `start` to `starting`.

```json
{
  "replaces": [
    ["start", "starting"]
  ]
}
```

### Two replacements
This will add replacement from `pot` to `potato`, and from `cat` to `cotato`.

```json
{
  "replaces": [
    ["pot", "potato"],
    ["cat", "cotato"]
  ]
}
```