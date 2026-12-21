# rattlex-markdown-html

Render a [Rattlex Markdown AST](https://github.com/chigwell/rattlex-markdown-ast)
as a UTF-8 HTML fragment or complete page. The renderer can consume trees from
a parser, an editor or a JSON import.

```rattlex
use rattlex_markdown_ast::{Document, Node};
use rattlex_markdown_html::render;

fn main() {
    let mut doc = Document::new();
    let p = doc.add(0, Node::new("paragraph"));
    let mut text = Node::new("text");
    text.literal = String::from("Tea & honey");
    doc.add(p, text);
    assert_eq!(render(&doc, true), "<p>Tea &amp; honey</p>\n");
}
```

## Choosing the output

| Function | Result |
| --- | --- |
| `render(&doc, true)` | Fragment with escaped source HTML and scheme filtering. |
| `render(&doc, false)` | Fragment with source HTML and all URIs enabled. Use only for trusted inputs. |
| `render_with(&doc, safe, filter_uri, standalone)` | Select HTML escaping, URI filtering and a page wrapper independently. |
| `try_render_with(&doc, safe, filter_uri, standalone)` | The same options, with an explicit AST error on invalid input. |

The first three functions return an empty string for an invalid tree. The last
function returns a `Result<String, AstError>`. Validation rejects cycles, bad node
IDs and unreachable nodes before writing HTML.

URI filtering applies to generated links and images. It replaces rejected
destinations with an empty attribute. It cannot filter links embedded in raw
HTML. Always enable both controls for untrusted input. See the
[URI policy](https://github.com/chigwell/rattlex-uri) and
[HTML escaping rules](https://github.com/chigwell/rattlex-html-escape).

## One-shot conversions

With rattlex-markdown 0.1.2, pass `Html::new(safe, filter_uri, standalone)` to
`Parser::finish_with`. Call `finish()` on the returned `Output::Events` buffer.
For `Output::Tree`, pass the document and the same options to `try_render_with`.
Both routes share link filtering, escaping and page wrappers. Use the tree API
when you need to inspect source positions or edit nodes.

## Tree conventions

The renderer uses an explicit traversal stack. Tight lists suppress paragraph
tags directly inside items. Image descriptions flatten inline formatting to
escaped text. The renderer escapes unknown nodes' literal text.

For GFM, set the document root's `info` to `gfm` to apply the disallowed-tag
filter even when raw HTML is enabled. Structural nodes control tables,
strikethrough and task checkboxes. Heading IDs come from `heading.info`.
A `toc` node holds links with heading levels. Footnote references and definitions
share a numeric `start`. Math is emitted as escaped source within a span.
Front matter has no HTML output.

## Checks

The [runtime suite](tests/main.rt) covers safe output, URI policy overrides,
nested lists, code fences, extension nodes, malformed graphs and 10,000 levels
of emphasis. The integrated CommonMark comparisons live in
[rattlex-markdown](https://github.com/chigwell/rattlex-markdown).
A passing runtime suite does not establish a formal proof of the renderer.

The manual target `bazel build --jobs=1 //:rattlex_markdown_html.proved`
checks the renderer against the proof-enabled tree, escape and URI targets.
The default library remains available to callers that import JSON trees.
The renderer uses the same source files in both builds. The current contracts
do not specify every emitted output byte.
