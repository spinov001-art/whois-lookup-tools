# 🌐 WHOIS Lookup Tools

> WHOIS & domain intelligence — bulk lookups, expiry monitoring, registrar analysis. Python scripts + free APIs.

## Quick Start

```python
import requests

domain = "example.com"
# Using RDAP (modern WHOIS replacement, free, structured JSON)
data = requests.get(f"https://rdap.org/domain/{domain}").json()
print(f"Domain: {domain}")
print(f"Status: {data.get('status', [])}")
for event in data.get('events', []):
    print(f"  {event['eventAction']}: {event['eventDate'][:10]}")
```

## Features

| Script | What It Does |
|--------|-------------|
| `rdap_lookup.py` | Modern WHOIS via RDAP protocol (JSON) |
| `bulk_whois.py` | Scan 1000+ domains from CSV |
| `expiry_monitor.py` | Track domain expiration dates |
| `registrar_stats.py` | Analyze registrar distribution |
| `dns_recon.py` | DNS records + IP geolocation |

## Free APIs Used

- **RDAP** — Modern WHOIS replacement (rdap.org)
- **ip-api.com** — IP geolocation
- **SecurityTrails** — DNS history (free tier)
- **crt.sh** — SSL certificate transparency

## Related Projects

- [email-osint-toolkit](https://github.com/spinov001-art/email-osint-toolkit) — Email OSINT tools
- [python-security-tools](https://github.com/spinov001-art/python-security-tools) — Security scripts
- [awesome-free-apis-2026](https://github.com/spinov001-art/awesome-free-apis-2026) — 100+ free APIs

## 📫 Need Custom OSINT Tools?

**Email:** Spinov001@gmail.com | **Portfolio:** [spinov001-art.github.io](https://spinov001-art.github.io)


---

**Built by a developer who scrapes for a living.** 78 scrapers on [Apify Store](https://apify.com/knotless_cadence) | 400+ weekly clones on [awesome-web-scraping](https://github.com/spinov001-art/awesome-web-scraping-2026). Need data from any website? Get a custom scraper in 48 hours — $100 flat rate. Email **spinov001@gmail.com**

## License

MIT
