# Indexability Audit

- Site: `https://megacon.biz.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 37 |
| WORTHY | 18 |
| FIX-FIRST | 7 |
| NOT-INDEXABLE | 12 |
| Hard failures | 12 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 80 | NOT-INDEXABLE | canonical, sitemap, title |
| `/author/syamsul/` | 68 | NOT-INDEXABLE | canonical, sitemap, word_count, title, meta_description, structured_data |
| `/blog/` | 85 | WORTHY | sitemap, title, meta_description, images_alt |
| `/blog/page/2/` | 80 | WORTHY | sitemap, word_count, title, meta_description, images_alt |
| `/box-culvert/` | 87 | WORTHY | sitemap, title, meta_description |
| `/category/cinema/` | 75 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, images_alt |
| `/category/lifestyle/` | 75 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, images_alt |
| `/category/music/` | 75 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, images_alt |
| `/category/stories/` | 75 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, images_alt |
| `/category/uncategorized/` | 75 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, images_alt |
| `/cdn-cgi/l/email-protection/` | 48 | NOT-INDEXABLE | robots_meta, robots_txt, canonical, sitemap, word_count, title, meta_description, structured_data |
| `/client/` | 87 | WORTHY | sitemap, title, meta_description |
| `/cover-u-ditch/` | 87 | WORTHY | sitemap, title, meta_description |
| `/curabitur-nec-mi-urna` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/duis-eget-vehicula-tellus` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/fusce-id-nisi-in-est-semper-mattis-id-sed-enim` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/kanstin/` | 87 | WORTHY | sitemap, title, meta_description |
| `/kontak-kami/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/maecenas-tellus-dolor` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/morbi-ac-elit-non-lorem-aliquam-mattis-porttitor` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/pagar-beton/` | 87 | WORTHY | sitemap, title, meta_description |
| `/pellentesque-eget-justo-dui` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/pipa-beton-bertulang/` | 87 | WORTHY | sitemap, title, meta_description |
| `/pipa-drainase/` | 87 | WORTHY | sitemap, title, meta_description |
| `/portfolio/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/privacy-policy/` | 87 | WORTHY | sitemap, title, meta_description |
| `/produk/` | 87 | WORTHY | sitemap, title, meta_description |
| `/road-barrier/` | 87 | WORTHY | sitemap, title, meta_description |
| `/sheet-pile/` | 87 | WORTHY | sitemap, title, meta_description |
| `/tentang-kami/` | 87 | WORTHY | sitemap, title, meta_description |
| `/terms-and-conditions/` | 87 | WORTHY | sitemap, title, meta_description |
| `/u-ditch/` | 87 | WORTHY | sitemap, title, meta_description |
| `/welcome-to-cloudways` | 69 | FIX-FIRST | sitemap, indegree, click_depth, title, meta_description, images_alt |
| `/wp-content/uploads/astra-sites/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wc-logs/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/woocommerce_uploads/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wpforms/cache/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
