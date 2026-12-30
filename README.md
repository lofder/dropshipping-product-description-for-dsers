# Product Description Generator for Dropshipping with DSers — SEO, Variants & Translations

Write product titles and descriptions for dropshipping products with DSers: from the supplier's real data with no invented claims, in your store's language, with clean variant names, image alt text, and SEO fields, saved to your DSers Import List once you agree or ready to paste for live products.

If you dropship with DSers, ask Claude to write the product page for a supplier product. Claude reads the supplier's listing through your DSers account, keeps the facts and drops the rest, and writes a listing you can publish:

- **Titles**: two or three options that start with what the product is, without the supplier's years, "Hot Sale", "Free Shipping", piece counts, or other brands' names.
- **Descriptions**: an opening line, bullet points, a specifications table, what is in the box, and sizing or care notes, in simple HTML, written only from what the supplier's data states. Anything a claim would need that the data does not show comes back as a short question instead of a guess.
- **Variant names**: codes such as "A" and "B" or names in another language renamed to names shoppers understand, shown as a before-and-after table.
- **Your store's language and market**: the listing is written in the language your store sells in, not translated word for word, and EU listings get the list of safety information the supplier has to provide.
- **Search fields**: an SEO title, a meta description, a URL handle, and image alt text for the images whose content the data shows.
- **Save it in DSers**: once you agree in the chat, Claude adds the product to your DSers Import List (if it is not there yet) and saves the new title, description, variant names, and alt text to the draft. Nothing is published.
- **Products already in your store**: DSers does not change a published product's text, so Claude gives each field ready to paste, or rewrites many Shopify products from your own CSV export.

Claude never adds a material, measurement, certification, or health claim the supplier's data does not state.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and three reference files of its skill come from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| product-description | Titles, descriptions, variant names, image alt text, SEO title, meta description, and URL handle for a dropshipping product, from a supplier link, a DSers Import List product, or a product already in your store, in your store's language; saved to the DSers Import List after you agree, or ready to paste |

## Try it

- "Write a product title and description for this AliExpress product." followed by the product link
- "Clean up the products in my DSers Import List: the titles still read like the supplier's."
- "My store sells in France. Write this listing in French." followed by a product link
- "Write the SEO title, meta description, and URL handle for this product."
- "My Shopify descriptions are copied from AliExpress. Rewrite them."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Product Description Generator, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install dropshipping-product-description-for-dsers --marketplace lofder/dropshipping-product-description-for-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/dropshipping-product-description-for-dsers` first, then `/plugin install dropshipping-product-description-for-dsers@dropshipping-product-description-for-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_product_description&utm_content=readme)
- A DSers plan that includes MCP Connection ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)). DSers asks you to connect a store before you choose a plan.
- A store connected to DSers. Writing a listing from a supplier link needs nothing else; saving it adds the product to your DSers Import List.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).


## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)


## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)


## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-product-description-for-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The skill reads your DSers stores, supplier products, the products in your DSers Import List, and the products in your stores with the supplier products they are mapped to.
- The skill changes two things, both only after you agree in the chat: it adds a supplier product to your DSers Import List as a draft, and it saves a draft's title, description, specifications, variant names, and image alt text. Neither publishes anything or changes your store. It shows the exact text before saving it.
- The DSers server has other tools that act in your name, whether or not this plugin's skill uses them: publishing products to your stores and changing their prices and stock; sending tracking numbers to your stores and tracking emails to your buyers; deleting products from the DSers Import List, and options or variants from a product; placing and cancelling supplier orders and creating payment links for them, which you pay on the supplier's checkout page; and connecting or reauthorizing stores, which gives DSers access to them.
- Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **A published product didn't change**: DSers saves text only to products in the Import List. For a published product, paste the text Claude gives into your store's product page.
- **The size chart is a picture**: Claude cannot read text inside images. It keeps the supplier's size chart image and writes a text table once you give the measurements.
- **The SEO title and meta description aren't in DSers**: the Import List draft has no fields for them. Paste them into your store's product page after publishing.
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-product-description-for-dsers@dropshipping-product-description-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-product-description-for-dsers/issues)

## License

[MIT](LICENSE)
