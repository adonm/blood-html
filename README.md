# blood-html (`html`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, `deps: []`, zero `unsafe`, zero FFI) **WHATWG HTML5** tokenizer, tree builder, and flat value-type DOM arena (`namespace html`).

## Features

- **Zero runtime dependencies & zero capabilities** — `deps: []`, `caps: []`, zero `unsafe`, no C/C++ dependencies.
- **WHATWG HTML5 Tokenizer & Tree Builder** — full insertion mode state machine (initial, head, body, frameset, table, select, template, foreign content, plaintext), RCDATA/RAWTEXT/script escaped & double-escaped states, implicit tag closing, foster parenting, and named/numeric HTML character reference decoding (`decode_entities`).
- **html5lib Tree-Construction Conformance** — passes **148 / 148 (100%)** across `tests1.dat` (112/112, including bogus comments, processing instructions, unclosed RAWTEXT/RCDATA EOF, and `<frameset>` insertion modes), `adoption01.dat` (17/17, 8-iteration Adoption Agency Algorithm + Noah's Ark formatting cap), and `tables01.dat` (19/19, implicit `<tbody>`/`<tr>`/`<colgroup>`, `<col>` attributes, foster parenting, and SVG HTML integration points).
- **Foreign SVG & MathML Namespaces** — tracks `HTML_NS`, `SVG_NS`, and `MATHML_NS`, adjusts SVG camelCase tag names (`foreignObject`, `linearGradient`, `clipPath`, `feGaussianBlur`, `textPath`, etc.) and SVG/MathML attribute names (`viewBox`, `preserveAspectRatio`, `definitionURL`, etc.), and handles HTML/MathML integration points and foreign breakout tags.
- **`<template>` & Declarative Shadow DOM** — parses inert `<template>` trees into `template_content` `DocumentFragment`s, supports `Arena.attach_shadow`, and attaches open/closed Declarative Shadow DOM roots via `<template shadowrootmode="open"|"closed">`.
- **Flat Value-Type DOM Arena** — compact 32-bit `NodeId` handles with zero pointer cycles, DOM Level 4 tree mutation (`append_child`, `insert_before`, `replace_child`, `remove_child`, `clone_node`, `normalize`, hierarchy cycle guards), selectors & queries (`get_element_by_id`, `get_elements_by_tag_name`, `get_elements_by_class_name`, `query_selector`, `query_selector_all`), jsoup-style reader-visible text & tag extraction (`html.text`, `Arena.visible_text`, `html.tags`, `Arena.tags`), metadata helpers (`title`, `base_href`, `inline_stylesheets`, `stylesheet_links`, `image_srcs`, `inline_scripts`), and HTML serialization (`serialize_html`, `to_html`).
- **Property-Based Fuzz Verified** — backed by `verify` property suites checking DOM arena structural invariants across malformed HTML, deeply nested tables/formatting, and arbitrary byte/UTF-8 inputs.

## Installation

Add `html` to your Blood package (targets Blood `v0.0.19`):

```sh
blood pkg add --name html github:adonm/blood-html@v0.3.0
```

Or add the dependency directly in `package.blood` and run `blood pkg lock`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "html"
            source: .Git {
                url: "https://github.com/adonm/blood-html.git"
                tag: "v0.3.0"
            }
        }
    ]
}
```

## Quickstart

### Parse, query, mutate, and serialize an HTML5 document

```blood
let dom = html.parse_html("""
    <!doctype html>
    <html>
      <head><title>Hello &amp; Welcome</title></head>
      <body>
        <main id="app">
          <p class="lead">First paragraph
          <p>Second <b>bold <i>italic</b> text</i>
        </main>
      </body>
    </html>
""")

let title = dom.title() // .Some("Hello & Welcome")
if dom.query_selector("p.lead") is .Some(p) {
    dom.set_element_attr(p, "data-seen", "true")
}

let out = dom.to_html()
```

### Extract reader-visible text and tags in one line

```blood
// jsoup Document.text() semantics: includes <title>, skips <script>/<style>/<noscript>/<iframe>/<noframes>/<noembed>/<template>,
// treats block-level tags & <br>/<hr> as word boundaries while keeping inline tags adjacent,
// collapses ASCII whitespace to single spaces (preserving &nbsp; U+00A0), and trims.
let plain = html.text("<p>Hello</p><p>foo<b>bar</b><script>ignored()</script></p>")
// plain == "Hello foobar"

// Scoped visible text on a specific subtree (e.g., body-only without <title>)
let dom = html.parse_html("<head><title>Title</title></head><body><p>Body</p></body>")
let body_text = dom.visible_text(dom.body_or_root()) // "Body"

// One-liner tag & attribute extraction (also available as dom.tags("link"))
let links = html.tags(page, "link")
for link in links {
    if link.attr("rel") == .Some("alternate") {
        let feed_url = link.attr("href") ?? ""
    }
}
```

### Parse an HTML fragment (no implicit `<html>`/`<head>`/`<body>`)

```blood
let frag = html.parse_fragment("<ul><li>One<li>Two</ul>")
let serialized = frag.to_html() // "<ul><li>One</li><li>Two</li></ul>"
```

### Inspect `<template>` content and Declarative Shadow DOM

```blood
let dom = html.parse_html("""
    <div id="host">
      <template shadowrootmode="open"><p>Inside shadow</p></template>
      <span>Light DOM</span>
    </div>
""")

if dom.get_element_by_id("host") is .Some(host) {
    if dom.shadow_root(host) is .Some(sr) {
        let shadow_text = dom.text_content(sr) // "Inside shadow"
    }
}
```

## Public API (`namespace html`)

| Category | Symbols |
|---|---|
| **Parsing & Text** | `parse_html`, `parse_html_fragment`, `parse_fragment`, `text`, `tags`, `decode_entities`, `collapse_ws`, `ascii_lower`, `eq_ignore_ascii_case` |
| **Core Types & Constants** | `Arena`, `Node`, `NodeKind`, `NodeId`, `ElementData`, `Attr`, `TagInfo`, `ROOT_NODE`, `HTML_NS`, `SVG_NS`, `MATHML_NS` |
| **Node Creation** | `Arena.new`, `Arena.with_capacity`, `Arena.alloc`, `Arena.create_element`, `Arena.create_element_ns`, `Arena.create_text`, `Arena.create_comment`, `Arena.create_doctype`, `Arena.create_document_fragment` |
| **Tree Mutation & Guards** | `Arena.append_child`, `Arena.insert_before`, `Arena.replace_child`, `Arena.remove_child`, `Arena.clone_node`, `Arena.normalize`, `Arena.contains`, `Arena.is_connected`, `Arena.is_valid_hierarchy_insert`, `Arena.set_text_content`, `Arena.set_element_attr` |
| **Shadow DOM & Templates** | `Arena.attach_shadow`, `Arena.shadow_root`, `Arena.shadow_host`, `Arena.is_shadow_root`, `Arena.template_content_id`, `Arena.is_document_fragment` |
| **Inspection & Queries** | `Arena.len`, `Arena.children_ids`, `Arena.document_element`, `Arena.doctype_node`, `Arena.doctype_name_of`, `Arena.is_doctype`, `Arena.is_comment`, `Arena.tag_of`, `Arena.namespace_uri_of`, `Arena.get_element_attr`, `Arena.text_content`, `Arena.visible_text`, `Arena.tags`, `Arena.find_first_tag`, `Arena.get_element_by_id`, `Arena.get_element_by_id_in`, `Arena.get_elements_by_tag_name`, `Arena.get_elements_by_class_name`, `Arena.query_selector`, `Arena.query_selector_all`, `ElementData.attr`, `ElementData.id`, `ElementData.has_class`, `ElementData.set_attr`, `ElementData.effective_namespace_uri`, `ElementData.is_html_namespace`, `TagInfo.attr`, `NodeId.index` |
| **Document Helpers & Serialization** | `Arena.title`, `Arena.base_href`, `Arena.inline_stylesheets`, `Arena.stylesheet_links`, `Arena.image_srcs`, `Arena.inline_scripts`, `Arena.body_or_root`, `Arena.serialize_html`, `Arena.to_html` |

## Development

```sh
blood pkg lock
blood pkg fetch
blood check --all-errors
blood lint html
blood test
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
