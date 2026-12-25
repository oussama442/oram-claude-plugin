---
name: "design-my-oram-store"
description: Design or improve an Oram storefront using the Oram MCP tools. Use when the merchant asks to design a shop, update an existing storefront theme, or preview a new storefront layout in Arabic, French, or English.
---

# صمّم متجري

Use the Oram connector and the profile authorized to manage the store.

1. Read `oram_theme_capabilities_get` and `oram_theme_stores_get`. Use the supported template types and schema from the tools. When several stores could match the request, ask which store to design. Resolve an existing draft with `oram_theme_drafts_get` and `oram_theme_draft_get`. If the merchant has no store, prepare a theme draft for later use and direct them to Oram to create the store.
2. Use the merchant's language, branding, catalog and requested scope. Respect RTL for Arabic. Preserve the variants, prices, inventory, delivery, checkout and tracking managed by Oram. For coded themes, use the provided slots and Oram-managed media. Follow the tool's theme contract for layout, styling and interactive behavior, keep the result lightweight, preserve the native checkout and exclude private account data from customer content.
3. Use `oram_theme_draft_create_post` or `oram_theme_draft_update_post` and pass the revision from the latest read. Use `oram_theme_preview_post` to return the review link. Check the layout at mobile and desktop widths, including the first visible image, catalog, product details and the native checkout. Use managed images so storefronts benefit from Oram's responsive delivery. Move secondary media below the first screen where it fits the design.
4. Offer the preview for review. Apply the reviewed revision to the requested store's draft with `oram_theme_apply_post` only after the merchant confirms the target store and revision. Follow any confirmation action returned by the tool. Report whether the design is a separate draft, applied to a store draft, or published. Use Oram's publication controls for publication.
