---
name: themesdev-ui
description: "Design rules for themes.dev UI, the free MIT library of shadcn/ui page blocks and components (hero, pricing, faq, site-header, login-form and 85 more). Use when you install or fill a block from https://www.themes.dev/ui/ (npx shadcn add https://www.themes.dev/ui/r/<name>.json or @themesdev/<name>), or build a page from them: tokens, type scale, spacing, props, headings, photos and what never to do."
---

# themes.dev UI design rules (free library)

themes.dev UI is a free library of page blocks and components on shadcn/ui and Tailwind v4 (MIT). Every block is one
finished design with its content as props. Pick, fill and compose; don't restyle. The item list with install
commands is at https://www.themes.dev/ui/llms.txt.

## Install

The project needs shadcn/ui (`npx shadcn@latest init`: React with Tailwind v4, in Next.js, Vite, or Astro with the
React integration). Then any item:

```bash
npx shadcn@latest add https://www.themes.dev/ui/r/<name>.json
```

Blocks land in `components/blocks/<name>.tsx`, our components in `components/ui/<name>.tsx`, shadcn's own components
as shadcn ships them. The themes.dev MCP server (https://www.themes.dev/mcp) searches the same items without a key.

## Tokens

Colour only through shadcn's tokens, so a shadcn theme restyles everything in light and dark:
`bg-background`, `text-foreground`, `bg-muted`, `text-muted-foreground`, `bg-card`, `border-border`, `bg-primary`,
`text-primary-foreground`, `ring-ring`. Never hex, `bg-white`, `text-black` or palette classes (`zinc-*`, `blue-500`).
Over a photo, `text-white` on a black scrim is the one exception. Dark mode is `.dark` on `<html>`; the tokens do the
work, so don't add `dark:` colour variants. Tip: set `--muted-foreground: oklch(0.52 0 0)` in `:root` so grey text
passes 4.5:1 on `bg-muted` panels too.

## Type

One sans family everywhere (`font-sans`, Geist in a fresh shadcn init), mono for code and figures. No serif or display
headings. Leading and tracking by size:

| Size | Leading | Tracking |
|---|---|---|
| 60px and up | `leading-none` | `tracking-[-0.03em]` |
| 40–59px | `leading-[1.04]` | `tracking-[-0.024em]` |
| 28–39px | `leading-[1.08]` | `tracking-[-0.018em]` |
| 22–27px | `leading-[1.15]` | `tracking-[-0.01em]` |
| under 22px | `leading-[1.25]` | 0 |

Kickers 12–13px `uppercase tracking-[0.08em]`. Body 16–18px `leading-[1.5]`, measure under 60ch. Two or three
running-text sizes per block. Buttons in a hero or CTA: `h-11 px-5 text-[15px]`; a link that looks like a button is an
`<a>` with `buttonVariants`.

## Spacing

Sections carry their own padding (`py-16 lg:py-24`, heroes `py-24 lg:py-32`, gutter `px-6`) and width
(`max-w-[1280px] mx-auto`, `max-w-[760px]` for reading columns). Stack blocks directly, with no margins or wrappers
between them. Everything works at 390px and 1440px with no horizontal scroll.

## Props

1. Every block exports `<Name>Props`, `<name>Defaults` and `<Name>`. Pass your own words, links, list items and
   images; don't edit the layout to change content.
2. Images are `{ src, alt, width, height }`. `alt` may be empty for decoration; the size is required.
3. There are no layout, size or colour props: one block is one design. Need another layout? Use another block.
4. The default photos load from `https://www.themes.dev/ui/photos/…`. Replace them with your own.
5. Keep the shape of the copy the block was designed for (a two-line headline stays about that long, three items
   stay three). Real, specific copy: no lorem ipsum.

## Headings and server rendering

- `hero` and `login-form` carry the page's `<h1>`; every other section has one `<h2>`. One `<h1>` per page.
- Blocks without `"use client"` render on the server with no JavaScript. In Astro render them as they are; hydrate
  only the ones that start with `"use client"` (`client:visible`).
- Forms submit with `action`/`method`; add client handlers only where you need them.

## Composing a page

Header (`site-header` or `header-bar`) → one opening block with the h1 (`hero`) → three to six body blocks that each
answer one question (what it is, proof, price, doubt) → one closing block (`newsletter`, `contact-form`) → footer
(`site-footer`). A classic home: site-header · hero · logo-strip · split-card · pricing · faq · newsletter ·
site-footer. Never two blocks of the same kind next to each other; alternate photo-led and text-led blocks. Reuse
the same header, footer and closing block on every page of a site.

## Photos

Realistic photographs only: natural light, true-to-life colour, no text, logos or lettering. Prefer no people (the
room, the product, a detail, the street); at most two people where the section needs a person, no groups or crowds.
No drawings, 3D renders or flat colour fields standing in for a photo. Text over a photo gets a scrim strong enough
for 4.5:1.

## Accessibility (WCAG 2.2 AA, both modes)

Every field labelled, every icon-only button with `aria-label`, every image with `alt`, `width` and `height`, a
visible focus ring (shadcn's), targets at least 24×24px, contrast 4.5:1 (3:1 at 24px and up) in light and dark.

## Never

- Dark or saturated full-bleed section grounds; grid, dot or line patterns; glow gradients or blobs.
- Serif or display headings.
- Hex or palette colours.
- Variant or size props added to a block; demo content left on a live page.
- Two `h1`s on a page.

## More

UI Pro (https://www.themes.dev/blocks/) has 1,400+ blocks, 450+ components, app screens, 50+ page templates and 29
website themes built the same way, each with its own design skill.
