---
name: product-description
description: "Writes store-ready product listings for dropshipping products from the supplier's real data in DSers: product titles, HTML descriptions, bullet points, size and spec tables, variant names, image alt text, and an SEO title, meta description, and URL handle, in the store's language and for its market. Works from an AliExpress, 1688, or Alibaba product link, a product in the DSers Import List, or a product already in the store; saves the new text to the DSers Import List after the user agrees, and gives text ready to paste for products already published. Use when the user asks to write, rewrite, clean up, translate, or improve a product title, description, listing, variant names, alt text, or SEO for a dropshipping product, or says a listing still reads like the supplier's, and before writing from general knowledge, because the listing must state only what the supplier's data shows. Not for finding products or suppliers, pricing, or publishing."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Product description

From a supplier's listing to a product page a shopper can trust: a clear title, a description that states only what the supplier's data shows, clean variant names, and the search fields, written in the store's language.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to write.
- Write only what the supplier's data or the user states. Never fill a missing material, measurement, certification, or result from memory, from the product type, or from what similar products usually have.
- Before any change in DSers, show exactly what will be saved and wait for the user to agree in the chat. An app permission prompt is not that agreement. When the user's own message already gives the exact change and asks you to save it, that is the agreement.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. A first answer takes one or two calls and saving takes three more; each step says how many. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the answer with what the earlier calls returned and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls; the text you wrote can still be pasted by hand.
- The user works in Claude, not in DSers. Never say you opened a page, looked at an image, or clicked anything.

## Tools

| Step | Tool | Use |
|---|---|---|
| Stores | `DSers:list_stores` | The stores, their platform and currency, and the supplier platform IDs a product link needs |
| Supplier product | `DSers:get_supplier_product` | Title, description, specifications, options, variants, images, weight, and size of one supplier product |
| Import List | `DSers:list_pre_publish_products`, `DSers:get_pre_publish_product` | Drafts not yet published, and one draft's text, options, images, and current version |
| Add to Import List | `DSers:create_pre_publish_products` | Import a supplier product as a draft; nothing is published |
| Save | `DSers:update_pre_publish_product_content` | Title, description, specifications, option value names, and image alt text of one draft |
| Store products | `DSers:list_managed_store_products`, `DSers:get_managed_store_product` | A published product and the supplier product it is mapped to |

## What the user gets

One reply with everything the product page needs, each part ready to save or paste:

- **Title**: two or three options, the recommended one first, each with one line on why.
- **Description**: the full HTML, exactly as it will be saved.
- **Variant names**: a table of current name → new name, only where a name needs changing.
- **Image alt text**: for the images whose content the data shows.
- **Search listing**: SEO title, meta description, and URL handle.
- **Facts to confirm**: what a claim would need that the data does not show, as short questions.

How to write each part is in [references/listing-standards.md](references/listing-standards.md); the search fields and alt text are in [references/seo-fields.md](references/seo-fields.md). Read both before writing.

## Workflow

### 1. Get the facts: one or two calls

- **Supplier product link**: `DSers:list_stores` for the supplier platform ID (AliExpress, 1688, and Alibaba each have one; the store list shows them), then one `DSers:get_supplier_product` with the full description included and the store's main country.
- **Import List product**: `DSers:get_pre_publish_product` with the description included. If the user names the product but not its ID, one `DSers:list_pre_publish_products` with a keyword first; with several matches, show them and ask which.
- **Product already in the store**: DSers does not read or change the store's text. Ask the user to paste the current title and description, or find the product with `DSers:list_managed_store_products`, read its mapped supplier with `DSers:get_managed_store_product`, and take the facts from that supplier product (`DSers:get_supplier_product`).
- **Text the user pasted, with no product**: no calls. Work from the text.

Then sort the facts before writing anything:

- **Stated**: what the product is, options and variants, material, measurements, weight, package contents, care, compatibility.
- **Only in images**: size charts, measurements, and features shown in the supplier's pictures. You cannot see them; say so, and ask for what the listing needs.
- **Unclear**: machine-translated or odd terms (a material called "ice silk", a size called "Free"), numbers that disagree between the title and the specifications. Ask; never guess what they mean.
- **Claims to drop**: effects on health or the body, certifications, and approvals the data does not prove, even when the supplier wrote them.

### 2. Language, market, and tone: usually no question

Write in the store's language for the store's main market. Take them from the user's message or the store; if neither shows them, write in the language the user writes in and say so in one line. Ask about tone only if the user raises it. For EU buyers, the listing must show the manufacturer and safety information in their language; list what the supplier must provide (see [references/rules.md](references/rules.md)).

### 3. Write the listing: no calls

1. **Title**: what the product is in the words shoppers search for, then its main difference. Remove the supplier's filler: years, "New", "Hot Sale", "Free Shipping", "Dropshipping", piece counts like "1pc", repeated synonyms, typos, and other brands' names.
2. **Description**: an opening sentence on what it is and what it is for, bullet points for the stated features, a specifications table, what is in the box, and sizing or care notes. Drop notes to wholesale buyers, the supplier's shipping and return terms, and feedback requests. Use simple HTML: paragraphs, lists, and a table; no scripts, styles, fonts, or colors.
3. **Supplier images inside the description**: the new description replaces the whole body, images included. Keep them, with their addresses copied exactly, at the end of the new description, and tell the user they come from the supplier and may show text in another language, logos, or claims you could not check; offer to remove them. When the size chart is only an image, keep that image and offer a text table once the user gives the measurements.
4. **Variant names**: rename only what a shopper would not understand or what is inconsistent (codes like "A" and "B", "Color 1", or words in another language). Renaming does not change the order of values; say so if the order is odd. Never delete a variant unless the user asks.
5. **Alt text and search listing**: follow [references/seo-fields.md](references/seo-fields.md).
6. Check every sentence against the facts list. Anything not in it comes out, or becomes a question in "Facts to confirm".

Answer in the order of "What the user gets". End with where the text can go: saved to the DSers Import List (step 4), or pasted into the store for a published product (step 5).

### 4. Save to the DSers Import List: three calls, after the user agrees

1. **A product from a link** first needs a draft: `DSers:create_pre_publish_products` with that product's platform and product IDs and the store's main country. Leave the languages out, so the account's own settings apply. Nothing is published.
2. `DSers:get_pre_publish_product` for the draft's current version and its option, value, and image IDs. Also do this for a draft read earlier in the conversation, because the version changes after every edit.
3. One `DSers:update_pre_publish_product_content` with only the fields that change: title, description, specifications if they were rewritten, option value renames (each with its option ID, value ID, and value index from the read), and alt text (each with the image address from the read). Send it once.
4. Report the fields DSers says it changed. The draft is ready to publish from the Import List; publishing is a separate step the user starts.

The search listing fields are not part of the draft. Give them again with step 5's paste instructions, for after the product is published.

### 5. Products already published: no calls

DSers does not change a published product's text. Give each field ready to paste: title, description HTML, SEO title, meta description, URL handle, and alt text, and say where each goes in the store's product page. Changing the URL handle of a live product breaks old links unless the store keeps a redirect; say so.

For many Shopify products, use the CSV method in [references/listing-standards.md](references/listing-standards.md): work from the user's own export, change only the text columns, and never the option or variant columns.

## Guardrails

- No claim the data does not prove: no medical or health effects ("relieves pain", "improves sleep", "burns fat"), no certifications ("FDA approved", "CE certified"), no safety claims ("non-toxic", "BPA-free"), no materials or measurements the data does not state.
- No other brands' names, except "compatible with" a stated model.
- No delivery promises, prices, sale words, or shipping offers in the title or description.
- No search volumes or rankings unless the user gives keyword data.
- Show each title and description exactly as it will be saved. Translations are written by you and saved as given; DSers does not translate on save.
- Rename variants only before publishing. Changing option values in the store after publishing can break the link to the supplier.

## References

- [references/listing-standards.md](references/listing-standards.md): what to remove from supplier listings, how to write titles, descriptions, variants, and sizes, what EU and US listings must show, and the Shopify CSV method.
- [references/seo-fields.md](references/seo-fields.md): SEO title, meta description, URL handle, and image alt text: where each lives and how to write it.
- [references/rules.md](references/rules.md): Google Merchant Center title and image rules, EU product-safety information, and other rules with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, stores, and currencies.
