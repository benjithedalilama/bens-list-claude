# Ben’s List

Find a restaurant and see what to order. Ben Imadali has spent 10+ years eating his way around the world and asking local food nerds where to get the best meal for the money. **Vetted** means Ben has eaten there. **Want to go** means someone put it on his radar.

## Get started

Enable the Ben’s List plugin and its bundled remote connector. No Ben’s List account, API key or local server is required. If you’re using Claude chat without the plugin, follow the [connector setup guide](https://www.benslist.food/plugin/claude). One connection to `https://www.benslist.food/mcp/claude` is enough.

- Find me a dim sum spot Ben has tried in San Francisco. What should I order?
- Show me a map of ramen spots Ben has tried in Tokyo.
- I like L’Industrie Pizzeria in Williamsburg. Where else nearby has Ben eaten pizza?

In an interactive chat, use **Details** for similar spots or **View on map** to explore nearby. In Claude Code, try `/bens-list:find-spots ramen in Tokyo`. Text-only clients get a recommendation and link. If tools are missing, check the connection and start a new chat.

## Data and limitations

The read-only connector receives the search terms, areas, filters and restaurant identifiers needed to answer your request. A neighborhood is enough. Leave private information out of searches. Coverage varies, and hours and menus can change. The plugin cannot book tables, take orders or process payments. Ben’s List is free and funded only by optional website donations.

[Support](https://www.benslist.food/plugin/support) · [Privacy](https://www.benslist.food/plugin/privacy) · [Terms](https://www.benslist.food/plugin/terms)
