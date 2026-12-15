# Changelog

All notable changes to this project will be documented in this file.

This project follows semantic versioning.

## Unreleased

## 0.3.0 - 2026-12-15

- Added `seller-copilot` for broad seller questions and deeper analyses, such as
  margins and fees, pricing, product validation, suppliers, and competitors.
- Added Shopee Brasil support to `seller-copilot` and to the focused skills where
  Shopee data exists.
- Skills now render cards and charts inline when the data supports them.
- Reports now use the language of the request, not the language of the seller or
  the store.
- Skills now offer a downloadable file only where the client can produce one.
- Fixed `top-sellers-in-category`: it now checks estimates against the seller's
  real completed sales.
- Fixed `growing-leaf-category-tracker`: it now shows the number that the ranking
  uses.
- Fixed `seller-overview-tracker`: the monthly sales trend is now marked as an
  estimate.
- Removed links to JoomPulse seller and category pages, which do not exist.
- Added a Cursor plugin manifest (`.cursor-plugin/plugin.json`) and a root
  `mcp.json` so the same skills and JoomPulse MCP connector install in Cursor.
- Added a plugin icon and a privacy policy link to the Claude plugin manifest,
  and changed the plugin author name from `Joom` to `JoomPulse`.
- Removed the README screenshots and the CI scripts from the plugin files. The
  README now loads the screenshots from a fixed commit.

## 0.2.0 - 2026-08-13

- Renamed the plugin from `pulse-skills` to `joompulse-skills` to match the
  repository and the JoomPulse brand. Skills are now invoked as
  `/joompulse-skills:<skill>`.
- Fixed `homepage` and `repository` URLs, which still pointed at the old
  `joomcode/pulse-skills` path.
- Bundled `.mcp.json` so installing the plugin configures the JoomPulse MCP
  connector; users only need to sign in.
- Added product skills: `ml-product-analysis`, `product-change-monitor`,
  `my-product-vs-catalog`.
- Added category skills: `category-monitor`, `category-opportunity-index`,
  `growing-leaf-category-tracker`, `uncontested-niche-finder`,
  `high-demand-low-quality-finder`, `unbranded-products-in-category`,
  `new-growing-products-in-category`, `top-keywords-in-my-category`.
- Added seller and brand skills: `seller-overview-tracker`,
  `top-sellers-in-category`, `top-brand-position-tracker`.
- Added international skills: `fast-growing-international-products`,
  `popular-international-products`.
- Removed `international-product-matcher`.
- Shortened all `SKILL.md` descriptions to the 1024-character limit.

## 0.1.0 - 2026-06-16

- Initial public JoomPulse skills catalog.
- Added `pulse-find-exact-same-product`.
