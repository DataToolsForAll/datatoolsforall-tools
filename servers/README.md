# MCP Registry entries

One `server.json` per tool, in the [official MCP Registry](https://registry.modelcontextprotocol.io) format (schema `2025-12-11`). Each entry points at Apify's hosted MCP server, limited to one Actor with the `?tools=` parameter. The registry stores metadata only; there is no code to run here.

| Folder | Registry name | Remote URL |
|---|---|---|
| `bulk-domain-availability-checker` | `com.datatoolsforall/bulk-domain-availability-checker` | `https://mcp.apify.com/?tools=datatoolsforall/bulk-domain-availability-checker` |
| `lighthouse-pagespeed-audit` | `com.datatoolsforall/lighthouse-pagespeed-audit` | `https://mcp.apify.com/?tools=datatoolsforall/bulk-lighthouse-pagespeed-audit` |
| `mobile-app-tech-stack-detector` | `com.datatoolsforall/mobile-app-tech-stack-detector` | `https://mcp.apify.com/?tools=datatoolsforall/mobile-app-tech-stack-detector` |
| `sitemap-url-extractor` | `com.datatoolsforall/sitemap-url-extractor` | `https://mcp.apify.com/?tools=datatoolsforall/website-sitemap-extractor` |
| `us-business-registry-search` | `com.datatoolsforall/us-business-registry-search` | `https://mcp.apify.com/?tools=datatoolsforall/state-business-entity-search` |

The `Authorization` header is optional: clients that support OAuth sign in to Apify in the browser instead. Runs bill per event to the caller's own Apify account.

## Publishing (maintainer)

The names start with `com.datatoolsforall/`, so the registry checks ownership of the domain datatoolsforall.com: a TXT record on the domain holds the public half of an Ed25519 key, and `mcp-publisher` signs in with the private half. Using `mcp-publisher` from https://github.com/modelcontextprotocol/registry/releases:

```bash
mcp-publisher login dns --domain datatoolsforall.com --private-key "$MCP_PRIVATE_KEY"
for d in bulk-domain-availability-checker lighthouse-pagespeed-audit mobile-app-tech-stack-detector sitemap-url-extractor us-business-registry-search; do
  (cd "servers/$d" && mcp-publisher validate && mcp-publisher publish)
done
curl -s "https://registry.modelcontextprotocol.io/v0.1/servers?search=com.datatoolsforall"
```

For an update, raise `version` in the file (never reuse a version) and publish again.
