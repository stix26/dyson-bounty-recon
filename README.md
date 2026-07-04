# dyson.com Reconnaissance Summary

## Subdomain Enumeration
- **Tool:** subfinder
- **Subdomains found:** 2876
- **File:** subdomains.txt

## Live Hosts
- **Live hosts detected:** 66 (64 via curl scan + main domain + www)
- **File:** live-hosts.txt
- Common HTTP statuses observed: 200, 301, 302, 307, 401, 403, 404

## CORS Misconfiguration Check
- Tested on dyson.com, www.dyson.com, api.dyson.com, and top live hosts
- **No Access-Control-Allow-Origin misconfigurations detected** (no echo of attacker origin)

## Exposed Endpoints (Main Domain)

| Endpoint | dyson.com | www.dyson.com |
|----------|-----------|---------------|
| `/.git/config` | 301 (redirect) | 403 (blocked) |
| `/.env` | 301 (redirect) | 403 (blocked) |
| `/robots.txt` | 301 (redirect) | 200 (accessible) |
| `/sitemap.xml` | 301 (redirect) | 200 (accessible) |

### robots.txt highlights
- Disallows: `/forms/`, `/products/`, `/search-results`, `/basket`, CMS paths
- Sitemap: `https://www.dyson.com/sitemapindex.xml`

## Notes
- Main domain redirects to www.dyson.com (301)
- No sensitive endpoints (.git/config, .env) exposed — all return 403
- CORS appears properly configured
