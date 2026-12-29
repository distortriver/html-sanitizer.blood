# html-sanitizer.blood

[![ci](https://github.com/distortriver/html-sanitizer.blood/actions/workflows/ci.yml/badge.svg)](https://github.com/distortriver/html-sanitizer.blood/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/tag/distortriver/html-sanitizer.blood?label=release&color=dc1f3a)](https://github.com/distortriver/html-sanitizer.blood/releases)
[![Blood 0.0.25](https://img.shields.io/badge/Blood-0.0.25-dc1f3a)](https://blood-lang.org)
[![license](https://img.shields.io/github/license/distortriver/html-sanitizer.blood?color=dc1f3a)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/distortriver/html-sanitizer.blood.svg)](https://bloodpkg.org/pkg/distortriver/html-sanitizer.blood/)

Clean untrusted HTML in [Blood](https://blood-lang.org): comments, rendered Markdown, anything a user typed and a browser
will show. The Blood counterpart of [ammonia](https://github.com/rust-ammonia/ammonia),
[bluemonday](https://github.com/microcosm-cc/bluemonday) and [DOMPurify](https://github.com/cure53/DOMPurify).

- **An allowlist.** What the policy doesn't name is removed, and the rest is written afresh. No policy can allow a script.
- **Attacked in real browsers.** Tens of thousands of hostile inputs in Edge and Firefox, and [nothing ran](#how-it-was-tested).
- **Pure Blood.** `caps: []`, no dependencies, no FFI, and time that grows with length and not its square.

[Install](#install) · [Use](#use) · [Policies](#policies) · [Why it is safe](#why-a-browser-reads-the-output-the-same-way) · [Tests](#how-it-was-tested) · [Limits](#limits)

## Install

You need Blood 0.0.25. In your project:

```sh
blood pkg add github:distortriver/html-sanitizer.blood@v0.1.0 --name html_sanitizer
```

## Use

```blood
let html = html_sanitizer.clean("<p onclick=x>Hi <a href='java&#10;script:x'>you</a><script>x</script>")
// <p>Hi <a>you</a></p>
```

With a policy of your own:

```blood
let p = html_sanitizer.Policy.default()
p.allow_tags(["video"])?
p.allow_attrs("video", ["src", "controls"])?
p.drop_tags(["img"])?
p.id_prefix = .Some("comment-")
let html = html_sanitizer.clean_with(input, p)
```

Build a policy once and share it. [`example/`](example/main.blood) is a whole program: `echo '<b>x' | blood run sanitize_example.main`.

## Policies

| Start from | What it keeps |
|---|---|
| `Policy.default()`, which `clean` uses | Text formatting, headings, lists, tables, `details`, links and images, `language-*` classes on `code`, and task boxes |
| `Policy.strict()` | Text only. It is still HTML (`&lt;` stays escaped) |

| Change | Meaning |
|---|---|
| `allow_tags(tags)` | Keep these tags |
| `drop_tags(tags)` | Remove these with everything inside. Other unknown tags lose only the tag |
| `allow_attrs(tag, attrs)` | Allow attributes on one tag, or on all with `"*"` |
| `allow_classes(tag, classes)` | The same for classes; `"hl-*"` matches any ending. Without it `class` goes |
| `set_schemes(schemes)` | Replace the URL schemes `http`, `https`, `mailto` |
| `relative` | URLs without a scheme: `.Allow` (default), `.Deny`, or `.Resolve { base }` |
| `link_rel` | The `rel` forced on every link, `noopener noreferrer nofollow`; `""` turns it off |
| `id_prefix` | `.Some("x-")` keeps ids, prefixed, and `#links` to them. `.None` (default) drops ids |

Every function that takes names fails with `Error` for one that isn't lowercase or can't be made safe. No policy can allow `script`, `style`, `iframe`, `svg`, `math`, `template`, `textarea`, `title`, `object`, `meta`, `base` and their like, the attributes `on*`, `style`, `srcset`, `srcdoc`, or the schemes `javascript`, `vbscript`, `data`, `blob`. The full lists are at the top of [`policy.blood`](policy.blood).

Always so, in any policy:

- `script`, `style`, `iframe`, `svg`, `math`, `template` and other elements with text of their own rules go with their content. Comments, doctypes and CDATA go too.
- An attribute that holds a URL is checked on every tag, as the browser will read it: entities decoded, control characters and line breaks out.
- `input` is only ever written as a disabled checkbox.
- Elements nested deeper than 128 lose their tags and keep their text.

## Why a browser reads the output the same way

Mutation XSS needs the browser to parse the output differently from the sanitizer. That takes something that switches the tokenizer to other rules: a comment, a raw text element, or SVG and MathML. None of them is ever written. What is written is lowercase tags, double-quoted attributes and escaped text, so a browser finds exactly those tags, each of them allowed, wherever its tree construction then moves them. The nesting rules in [`nesting.blood`](nesting.blood) close `p`, `li`, `a`, tables and the like as a browser does. They make `clean(clean(x)) == clean(x)`; safety doesn't rest on them.

It has its own small tokenizer, because that argument needs exactly the standard's token rules and no tree, and the HTML parsers for Blood would each add a dependency to trust. The entity decoder and its table are copied from Blood's `pkg/html`, which no Blood release ships yet.

## How it was tested

`blood test` runs offline: cases ported from ammonia, DOMPurify and the OWASP filter evasion cheat sheet, random hostile input against a strict check of the output, and a check that time grows with length and not its square.

Before release the output was also compared with parsers that aren't ours: 38,000 random and known inputs under five policies in parse5, 25,000 distinct outputs in Edge 159 and as many in Firefox 162 with handlers armed, and 137,000 URLs in Edge. That found three ways Chromium on Windows turns an innocent-looking link into a `file:` URL (`\\host\share`, `C|/x`, `https:C|/x`), all refused now. Those scripts need Node and a browser, and aren't in this repository.

## Limits

- Put the result between tags of an HTML page in UTF-8. It isn't safe inside an attribute, `<script>`, `<style>`, `<textarea>`, `<title>` or SVG, or in XHTML. Don't change it afterwards.
- It doesn't know your framework. `{{ }}`, `v-html` or `hx-*` mean nothing here: keep the output out of client-side templates, and don't allow such attributes.
- Remote images stay, so a reader's browser fetches them and their host sees it. They can also point at a GET URL of your own site. Use `drop_tags(["img"])` or proxy them.
- An allowed class can restyle content with your CSS, and an allowed `form` can post anywhere: allow both with care.
- No inline CSS, `srcset`, `data:` images, embeds, SVG or MathML, not even by policy.
- Only `id`, `name` on links and `#links` get the prefix. `for`, `headers` and `aria-*` don't.
- `strict` joins the text of neighbouring blocks: `<p>a</p><p>b</p>` gives `ab`.
- Broken markup is closed rather than repaired: `<b><i>a</b>b</i>` loses the italics on `b`. An unclosed comment, `<script>`, `<svg>` or other dropped element takes the rest of the input with it.
- Checked in Chromium, Firefox and parse5, not in Safari. Nobody has audited it, and Blood itself is pre-alpha.

Found a bypass? Please [report it privately](https://github.com/distortriver/html-sanitizer.blood/security/advisories/new) first.

More for Blood: [telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood), Telegram bots · [libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood), phone numbers.

## License

[MIT](LICENSE). Two test files are under MPL 2.0 and CC BY-SA 4.0: see [NOTICE](NOTICE).
