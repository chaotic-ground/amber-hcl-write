# amber-hcl-write

Writes [HCL](https://github.com/hashicorp/hcl) from [Amber](https://amber-lang.com) scripts,
formatted as `tofu fmt` would format it. To read HCL, see
[amber-hcl-read](https://github.com/chaotic-ground/amber-hcl-read).

## Usage

Add it to your `Jura.toml` and run `jura install`:

```toml
[dependencies]
"github.com/chaotic-ground/amber-hcl-write" = "main"
```

Each function returns HCL text, and they nest:

```ab
import { hcl_string, hcl_list_lines, hcl_attribute, hcl_body, hcl_block } from "github.com/chaotic-ground/amber-hcl-write/hcl_write.ab"

main {
    const body = hcl_body([
        hcl_attribute("version", hcl_string("3.4.5")),
        hcl_attribute("constraints", hcl_string("~> 3.4")),
        hcl_attribute("hashes", hcl_list_lines([hcl_string("h1:abc="), hcl_string("zh:0123")])),
    ])
    echo(hcl_block("provider", ["registry.opentofu.org/hashicorp/http"], body))
}
```

prints

```hcl
provider "registry.opentofu.org/hashicorp/http" {
  version     = "3.4.5"
  constraints = "~> 3.4"
  hashes = [
    "h1:abc=",
    "zh:0123",
  ]
}
```

Values other than strings, such as numbers, `true` or `var.name`, are passed as their HCL text.
An empty string in `hcl_body` leaves a blank line, which also ends a run of lined-up attributes.

## Functions

This list is generated from the doc comments by `scripts/docs.sh`, which runs `amber docs`.

<!-- docs start -->

### `hcl_attribute`

```ab
pub fun hcl_attribute(name: Text, value: Text): Text
```

Returns the attribute `name = value`, with `value` already HCL.

### `hcl_key`

```ab
pub fun hcl_key(name: Text): Text
```

Returns `name` as an object key: as it is if it is an identifier, else quoted.

### `hcl_list`

```ab
pub fun hcl_list(items: [Text]): Text
```

Returns a one-line list of `items`, each already HCL, such as `["a", "b"]`.

### `hcl_list_lines`

```ab
pub fun hcl_list_lines(items: [Text]): Text
```

Returns a list of `items` with one item per line and a trailing comma, as tofu writes
`hashes` in a lock file. An empty list is `[]`.

### `hcl_object`

```ab
pub fun hcl_object(keys: [Text], values: [Text]): Text?
```

Returns a one-line object of `keys` paired with `values` (already HCL), such as
`\{ a = 1, "b c" = 2 }`. Fails if the lengths differ.

### `hcl_string`

```ab
pub fun hcl_string(text: Text): Text
```

Returns `text` as an HCL string literal, quotes included, with `\`, `"`, newlines, tabs,
carriage returns and the template openers `${` and `%{` escaped.

### `hcl_block`

```ab
pub fun hcl_block(kind: Text, labels: [Text], body: Text): Text
```

Returns a block of `kind` with `labels` (quoted for you) around `body`, indented by two
spaces per level. An empty body gives `kind "label" \{}` on one line.

### `hcl_body`

```ab
pub fun hcl_body(items: [Text]): Text
```

Joins attributes and blocks into a body, one per line, lining up the `=` of consecutive
one-line attributes as `tofu fmt` does. A multi-line item ends the run.

<!-- docs end -->

## License

[MPL-2.0](LICENSE)
