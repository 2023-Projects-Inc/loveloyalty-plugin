# Change storefront texts and look

Guide for the `loveloyalty` MCP server: which action reads and changes what customers see, and the
order of work for a second language. Everything here is live for customers the moment it is saved.
When the merchant gave the exact new wording, save it and show the old and the new version
afterwards; otherwise show both and get their agreement before the write.

## The actions

Every read is the read action `get_storefront_customizations` with a `section` (through
`run_read_action`). Read `get_action` for a write action before its first use.

- Wording of a storefront page: read `section: "texts"` with `page`, write
  `update_storefront_texts`
- Names of points, rules, rewards, tiers, benefits and memberships in another language: read
  `section: "rule_translations"` with `language`, write `update_rule_translations`. In the default
  language these names are changed with the save actions of the program guide.
- Colours, corner radius, widget placement: read `section: "style"`, write
  `update_storefront_style`
- Custom CSS: read `section: "custom_css"`, write `update_storefront_style`
- The loyalty page: `create_loyalty_page`. The blocks are added by the merchant in the theme
  editor, with the links of the reply.
- The Apple and Google Wallet pass: read `get_integrations` with `integration: "wallet"`, write
  `update_wallet_pass_settings`

## Change the wording of a page

1. Read the texts of the page, for example `cart`, `loyalty-page`, `thank-you`, `product` or
   `customer-account`; a wrong page name is refused with the list of all pages.
2. Find the key by its `label`, its `defaultText` and its saved `text`.
3. `update_storefront_texts` with only the keys that change. Keep the placeholders of a key (words
   between percent signs, such as `%points_name%`). An empty string brings the built-in default
   back.
4. Confirm from the reply; the page need not be read again.

If a saved text holds HTML, do not rewrite it: tell the merchant to edit that text on the storefront
page of the admin.

## Change wording in two languages

The language rule decides the order of work. While a language other than the default has no saved
text, each of its keys shows the text of the default language. Once it has one saved text, every key
that is not saved in that language shows the built-in English default, on every page.

1. Read the page in the default language and, with `language`, in the second language. The two
   reads can go together.
2. For the second language, if nothing is saved there yet: tell the merchant that the first saved
   text switches the rest of that language to the English defaults, and agree to translate every key
   of the pages the store uses in the same job. If texts are saved there already, change only the
   keys asked for.
3. Send one `update_storefront_texts` call per language; the calls can go together.

## Custom CSS

`customCSS` of `update_storefront_style` replaces the saved CSS as a whole. Read
`section: "custom_css"` to its end first, make the change in the complete CSS and send all of it; a
piece you did not read is lost. Show the merchant the difference. Custom CSS and the colours apply
to the storefront only, not to checkout and customer account blocks.
