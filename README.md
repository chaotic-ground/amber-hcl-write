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

| Function | Returns |
| --- | --- |
| `hcl_string(text)` | `text` as a quoted string, with `\`, `"`, control characters, `${` and `%{` escaped |
| `hcl_key(name)` | `name` as an object key: bare if it is an identifier, else quoted |
| `hcl_list(items)` | `[a, b]` from items that are already HCL |
| `hcl_list_lines(items)` | The same list with one item per line and a trailing comma |
| `hcl_object(keys, values)` | `{ a = 1, "b c" = 2 }`; fails if the lengths differ |
| `hcl_attribute(name, value)` | `name = value` |
| `hcl_body(items)` | Attributes and blocks one per line, with the `=` of consecutive one-line attributes lined up |
| `hcl_block(type, labels, body)` | `type "label" { … }` with the body indented; the labels are quoted for you |

Values other than strings, such as numbers, `true` or `var.name`, are passed as their HCL text.
An empty string in `hcl_body` leaves a blank line, which also ends a run of lined-up attributes.

## License

[MPL-2.0](LICENSE)
