# guty

Minimal TypeScript CLI that compiles a narrow TSX-like Gutenberg structure into WordPress block markup.

> [!NOTE]
> Guty is usable but still evolving. APIs, output, and supported blocks may change without notice.

## Commands

Compile the TypeScript package into `build/`:

```bash
npm run build
```

Run the test suite once:

```bash
npm test
```

Rebuild the package and regenerate the example output in `dist/`:

```bash
npm run dev
```

Compile examples directly into `dist/` after the package has been built:

```bash
node build/cli.js build examples --out dist
```

Watch examples and rebuild changed output after the package has been built:

```bash
node build/cli.js watch examples --out dist
```

## MVP

Supported elements:

- `Page`
- `Section`, `Container`, `Main` (group wrappers)
- `Columns`, `Column`
- `Heading`, `Paragraph`
- `Pattern`
- `Header`, `Footer`, `TemplatePart`
- `SiteLogo`
- `Navigation`, `NavigationLink`
- `Button`, `Buttons`
- `List`, `ListItem`
- `Link` (inline, child of `ListItem` only)
- `Cover`, `Image`, `Spacer`
- `Details`, `Html`, `Shortcode`
- `Query`, `PostTemplate`, `QueryPagination`, `QueryPaginationPrevious`,
  `QueryPaginationNext`, `QueryNoResults`, `QueryTitle`
- `PostTitle`, `PostDate`, `PostContent`, `PostFeaturedImage`, `PostExcerpt`
- `Block` (generic escape hatch for any registered block)

Example input:

```tsx
<Page>
  <Section>
    <Container>
      <Heading level={1}>Welcome</Heading>
      <Paragraph>Hello from Guty.</Paragraph>
    </Container>
  </Section>
</Page>
```

`Pattern` is a void element that references a registered block pattern by slug.
Its only supported attribute is `slug` (matching the WordPress `core/pattern`
block):

```tsx
<Pattern slug="guty/hero" />
```

compiles to:

```html
<!-- wp:pattern {"slug":"guty/hero"} /-->
```

`Header` is sugar over `core/template-part` with `tagName="header"` and
`area="header"` pre-set. It requires only a `slug` prop:

```tsx
<Header slug="header" />
```

`Main` is the same group sugar as `Section`/`Container`, wrapped in a `<main>`
tag instead. `TemplatePart` is the general form behind `Header`/`Footer` for
any non-standard area: `slug` (required), plus `tagName`, `area`, and
`theme`.

`Section` and `Container` accept the shared group props `className`, `align`
(`"wide"` | `"full"`), `backgroundColor`, `textColor`, and `layout` (passed
through to the block, e.g.
`{ type: "flex", justifyContent: "space-between" }`). Without a `layout` prop
these default to `{ type: "constrained" }`.

The shared native group props also include:

- `tagName` for overriding the saved wrapper tag
- `textAlign`, which maps to `style.typography.textAlign`
- `fontSize` and `fontFamily`
- `layoutType`, `layoutContentSize`, and `layoutOrientation` as layout sugar
- spacing sugar: `p`, `px`, `py`, `pt`, `pr`, `pb`, `pl`, `m`, `mx`, `my`,
  `mt`, `mr`, `mb`, `ml`
- `style` as a limited escape hatch for supported `spacing` / `typography`
  values

`SiteLogo` maps to `core/site-logo`. It is a void element and supports a narrow
set of explicit props today: `className`, `width`, `isLink`, `opensInNewTab`,
`linkTarget`, `rel`, and `shouldSyncIcon`.

`Columns` maps to `core/columns` and `Column` maps to `core/column`.
`Columns` supports `className` and `verticalAlignment`. `Column` supports
`className`, `width`, and `verticalAlignment`.

`Navigation` maps to `core/navigation` (`overlayMenu`, plus the shared group
props) and contains `NavigationLink` (void; `label`, `url`, `opensInNewTab`) and
`Button` elements. `Button` maps to `core/button` and takes `className` and
`url`; its text comes from its single text child. Note that WordPress escapes
`--` to a unicode escape in block-comment attributes (a literal `--` would
close the HTML comment) — this is expected and round-trips on parse.

```tsx
<Section className="site-header" align="full">
  <Container layout={{ type: "flex", justifyContent: "space-between" }}>
    <SiteLogo width={120} isLink />
    <Navigation overlayMenu="mobile">
      <NavigationLink label="Home" url="/" />
      <Button className="cta" url="/store">Browse</Button>
    </Navigation>
  </Container>
</Section>
```

`Footer` is the counterpart to `Header` — sugar over `core/template-part` with
`tagName="footer"` and `area="footer"` pre-set. It requires only a `slug` prop:

```tsx
<Footer slug="footer" />
```

`Buttons` maps to `core/buttons`, a group wrapper for `Button` children —
supports `className` and `layout`.

`Cover` maps to `core/cover`. Supports `url` (theme-relative paths are
resolved like `Image`), `dimRatio`, `minHeight`, `minHeightUnit`, plus the
shared group props (`align`, `className`, `style`). Children compile as inner
blocks (e.g. a `Heading`/`Paragraph` overlay).

`Image` maps to `core/image`. Supports `src` (theme-relative paths are
resolved against the theme root), `alt`, `width`, `height`, `scale`,
`sizeSlug`, `linkDestination`, `linkUrl`, `className`, `align`, `style`, and
spacing sugar.

`Spacer` maps to `core/spacer`, a void element. Supports `height` and spacing
sugar.

`Details` maps to `core/details`. Optional `summary` string prop; children
compile as inner blocks.

`Html` maps to `core/html` and `Shortcode` maps to `core/shortcode` — both
take a single raw text child, emitted verbatim as `innerHTML`.

### Query loop

`Query` maps to `core/query` (`queryId`, `query`, `layout` object props, plus
children as inner blocks). `PostTemplate` maps to `core/post-template`
(`style`, `layout`). `QueryPagination` maps to `core/query-pagination`
(`layout`), wrapping void `QueryPaginationPrevious` /
`QueryPaginationNext`. `QueryNoResults` maps to `core/query-no-results`
(children as inner blocks). `QueryTitle` is void: `type`, `textAlign`,
`fontSize`.

Void post-context elements: `PostTitle` (`level`, `isLink`, `fontSize`),
`PostDate` (`fontSize`), `PostContent` (`layout`), `PostFeaturedImage`
(`isLink`), `PostExcerpt` (`moreText`, `excerptLength`).

`List` maps to `core/list` and `ListItem` maps to `core/list-item`. `ListItem`
accepts text children or `Link` inline elements. `Link` is an inline element
only valid as a child of `ListItem` — it renders to an `<a>` tag in the item's
innerHTML. Props: `href` (required), `target`, `rel`. Text is passed as
children:

```tsx
<List>
  <ListItem>Plain text item</ListItem>
  <ListItem><Link href="/about">About</Link></ListItem>
  <ListItem><Link href="https://example.com" target="_blank" rel="noopener">External</Link></ListItem>
</List>
```

`Block` is the generic escape hatch for any registered block that doesn't have a
dedicated element (including third-party blocks like `demo-store/*`). The `name`
prop is the namespaced block name; every other prop becomes a block attribute,
in the order written. No children renders a self-closing block; children render
a wrapperless container:

```tsx
<Block name="demo-store/item-index" perPage={12} pagination="none" orderby="featured" />
```

compiles to:

```html
<!-- wp:demo-store/item-index {"perPage":12,"pagination":"none","orderby":"featured"} /-->
```

```tsx
<Block name="demo-store/grid" columns={3}>
  <Block name="demo-store/card" id={1} />
</Block>
```

compiles to:

```html
<!-- wp:demo-store/grid {"columns":3} -->
<!-- wp:demo-store/card {"id":1} /-->
<!-- /wp:demo-store/grid -->
```

(`name` is reserved and never emitted as an attribute.)

For blocks with a real `save.js`, Guty can render the actual WordPress save
output instead of requiring pasted HTML. Point the CLI at one or more block
source roots that contain `block.json` + sibling `save.js` files:

```bash
guty build examples --out dist --blocks ../../plugins/demo-blocks/src
```

You can also set block roots in `guty.config.json` in either the current
working directory or the input root:

```json
{
  "blocks": ["../../plugins/demo-blocks/src"]
}
```

Then author the block with attributes only:

```tsx
<Block
  name="demo-blocks/marquee"
  text="Example Studio <span>Demo</span>"
  direction="left"
  animationDuration={30}
  class="my-class"
  py={40}
/>
```

When the block is registered, Guty executes its real `save` function in Node,
renders it through `@wordpress/element`, and emits that markup between the
`<!-- wp:* -->` comments. A raw HTML string child still wins as an explicit
override/fallback, and unregistered blocks keep the current self-closing or
wrapperless-container behavior.

`Block` also supports a small amount of attribute sugar before serialization:

- `class` merges into `className`
- `p`, `px`, `py`, `pt`, `pr`, `pb`, `pl` map to `style.spacing.padding.*`
- `m`, `mx`, `my`, `mt`, `mr`, `mb`, `ml` map to `style.spacing.margin.*`
- bare numeric spacing values become `var:preset|spacing|N`
- `align`, `fontSize`, and `fontFamily` pass through as block attributes

The `useBlockProps.save` shim currently covers a documented subset of WordPress
supports: default `wp-block-*` classes, custom `className`, `align`, spacing,
and typography-derived classes/styles. Less common supports may need adding as
new blocks require them.

If you want to bypass real-save rendering entirely, pass a single raw HTML
string child — it is emitted verbatim between the block comments:

```tsx
<Block name="demo-blocks/marquee" direction="left">
  {`<div class="wp-block-demo-blocks-marquee">...</div>`}
</Block>
```

A string child (raw HTML) and element children (inner blocks) cannot be mixed.
Note WordPress escapes `<`, `>`, `&`, `"`, and `--` to unicode escapes inside the
block-comment attribute JSON to keep the comment valid; this is expected and
round-trips on parse.

Native WordPress FSE content is organized by top-level directory under the chosen input root:

- `templates/` -> `.html`
- `parts/` -> `.html`
- `patterns/` -> `.php`

Example layout:

```text
examples/
  templates/
  parts/
  patterns/
```

Build command:

```bash
guty build examples --out dist
```

Watch command:

```bash
guty watch examples --out dist
```

You can also pass `--watch` to the build command:

```bash
guty build examples --out dist --watch
```

This preserves the directory structure in `dist/`, so `examples/templates/front-page.guty.tsx` becomes `dist/templates/front-page.html`, while `examples/patterns/hero.guty.tsx` becomes `dist/patterns/hero.php`.

Pattern files must include leading Guty metadata comments before the exported TSX:

```tsx
// @guty pattern
// title: Hero
// slug: theme/hero
// categories: featured, banner
// viewportWidth: 1400
// package: ThemeName

<Page>{/* ... */}</Page>
```

Supported metadata keys: `title` and `slug` (required), plus `description`,
`categories`, `keywords`, `viewportWidth`, `inserter`, and `package`. All render
as `Label: value` docblock lines except `package`, which renders as a
`@package` tag preceded by a blank line (WordPress convention).
