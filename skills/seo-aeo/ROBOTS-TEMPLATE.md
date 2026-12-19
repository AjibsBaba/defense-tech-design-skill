# robots.txt template

Save this as `/robots.txt` at the site root. **Ask the user for the `ai-train` value**, because it is a policy choice. `search` = search indexing, `ai-input` = quoting in AI answers, `ai-train` = model training ([contentsignals.org](https://contentsignals.org/)).

```
User-agent: *
Allow: /
Disallow: /login
Content-Signal: search=yes, ai-input=yes, ai-train=no

Sitemap: https://example.com/sitemap.xml
```
