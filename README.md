# Salla / Zid to WooCommerce 301 Redirect Map Generator

Zero-dependency Python CLI that converts a **Salla or Zid → WooCommerce** URL mapping CSV (including Arabic UTF-8 slugs) into production-ready 301 redirect rules for:
1. **Apache / LiteSpeed (`.htaccess`)**
2. **Nginx (`location ~* ... return 301`)**
3. **Cloudflare Bulk Redirects (`cloudflare_bulk_301.csv`)**

Built and maintained by **Ofook Information Technology Establishment (Ofook IT)** — Saudi Arabia since 2014.

- **Arabic Migration Guide:** [نقل متجر من سلة أو زد إلى ووكومرس بدون توقف أو خسارة السيو](https://ofook.com/%D9%86%D9%82%D9%84-%D9%85%D8%AA%D8%AC%D8%B1-%D9%85%D9%86-%D8%B3%D9%84%D8%A9-%D8%A7%D9%84%D9%89-%D9%88%D9%88%D9%83%D9%88%D9%85%D8%B1%D8%B3/)
- **English E-Commerce Guide:** [Web & Independent E-Commerce Development in Riyadh & Jeddah](https://ofook.com/en/web-ecommerce-development-riyadh-jeddah/)

---

## Quick Usage

```bash
python generate_redirects.py --input sample_urls.csv --domain https://yourstore.sa --out-dir dist
```

Outputs:
- `dist/htaccess_301.txt`
- `dist/nginx_301.conf`
- `dist/cloudflare_bulk_301.csv`

## License

MIT — see [LICENSE](LICENSE).
