# Axy plugin

This plugin connects Claude to your Axy knowledge graphs. It adds the Axy connector (a remote MCP server at `https://mcp.axy-app.com/mcp`) and two skills:

- `axy-paper-to-draft`: turn a paper into a private Draft of nodes and relationships.
- `axy-set-up-graph`: find, create or extend a knowledge graph.

You need an Axy account. You sign in to the connector the first time you use it. We tell every assistant to ask before it writes. The app controls whether it does.

## Install on claude.ai

1. Open Customize > Plugins at https://claude.ai/customize/plugins.
2. Select Add, then Add marketplace.
3. Enter `Axy-Science/axy-plugin` and add it.
4. Select the `axy` plugin and select Add.
5. Open the plugin, then connect the Axy connector and sign in.

On Team and Enterprise plans, an Owner first adds the Axy connector under Organization settings > Connectors. Then each member follows the steps above.

## Install in Claude Code

```
/plugin marketplace add Axy-Science/axy-plugin
/plugin install axy@axy-science
```

Then run `/reload-plugins`. Use `/mcp` to sign in to the Axy connector.

## Guides

Step-by-step guides are at https://axy-app.com/guides/.

## Support

Write to info@axy-app.com.

## License

MIT. See `LICENSE`.
