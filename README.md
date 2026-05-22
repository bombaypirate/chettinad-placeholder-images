# Chettinad Placeholder Images

![Chettinad Placeholder Images — Banner](Full%20Width/fw_email-header_600x200.jpg)

A free, open-source set of placeholder images for WordPress themes and web projects, inspired by the beautiful tile patterns of **Chettinad**, Tamil Nadu — specifically the handcrafted *Athangudi* tile tradition found in the grand *naattukotai* mansions of the region.

These images are released under **CC0 1.0 Universal** — no attribution required, free for any use including commercial projects.

---

## Why Chettinad?

Most placeholder image sets are generic, forgettable, and culturally rootless. These are not. The Athangudi tile is one of India's most distinctive craft traditions — geometric, botanical, warm, and unmistakably South Indian. Using these as placeholders gives your theme a visual identity from day one, and honours a craft that deserves wider recognition.

---

## What's Included

12 images across 3 formats (PNG, JPG, WebP) = **36 files total**

## Preview

<table>
  <tr>
    <td align="center"><strong>Hero (1920 × 1080)</strong><br><img src="Full%20Width/fw_hero_1920x1080.jpg" alt="Hero Image"></td>
    <td align="center"><strong>Page Banner (1600 × 500)</strong><br><img src="Full%20Width/fw_banner_1600x500.jpg" alt="Page Banner"></td>
  </tr>
  <tr>
    <td align="center"><strong>Blog Featured (1200 × 630)</strong><br><img src="Content%20-%20Social/cs_blog-featured_1200x630.jpg" alt="Blog Featured Image"></td>
    <td align="center"><strong>Twitter / X Card (1200 × 675)</strong><br><img src="Content%20-%20Social/cs_twitter-card_1200x675.jpg" alt="Twitter Card"></td>
  </tr>
  <tr>
    <td align="center"><strong>Social Square (1080 × 1080)</strong><br><img src="Content%20-%20Social/cs_social-square_1080x1080.jpg" alt="Social Square"></td>
    <td align="center"><strong>Gallery (1200 × 900)</strong><br><img src="Content%20-%20Social/cs_gallery_1200x900.jpg" alt="Gallery Image"></td>
  </tr>
  <tr>
    <td align="center"><strong>Product (800 × 800)</strong><br><img src="UI/ui_product_800x800.jpg" alt="Product Image"></td>
    <td align="center"><strong>Author Avatar (300 × 300)</strong><br><img src="UI/ui_avatar_300x300.jpg" alt="Author Avatar"></td>
  </tr>
</table>

---

### 📁 Full Width
For hero images, banners, and full-bleed layouts. Based on **Pattern 1** (grid tile layout).

| File | Dimensions | Use Case |
|------|-----------|----------|
| `fw_hero_1920x1080` | 1920 × 1080 px | Hero / landing page |
| `fw_banner_1600x500` | 1600 × 500 px | Page banner / inner header |
| `fw_hero-mobile_768x1024` | 768 × 1024 px | Mobile hero (srcset) |
| `fw_video-poster_1280x720` | 1280 × 720 px | Video poster image |
| `fw_email-header_600x200` | 600 × 200 px | Email / newsletter header |

### 📁 Content - Social
For blog posts, galleries, social sharing, and post loops. Based on **Pattern 2** (diagonal tile layout).

| File | Dimensions | Use Case |
|------|-----------|----------|
| `cs_blog-featured_1200x630` | 1200 × 630 px | Blog featured image / OG image |
| `cs_twitter-card_1200x675` | 1200 × 675 px | Twitter / X card |
| `cs_social-square_1080x1080` | 1080 × 1080 px | Instagram / social feed |
| `cs_gallery_1200x900` | 1200 × 900 px | Gallery / photo album |
| `cs_loop-card_400x267` | 400 × 267 px | Post loop / card thumbnail |

### 📁 UI
For interface elements. Based on **Pattern 2**.

| File | Dimensions | Use Case |
|------|-----------|----------|
| `ui_product_800x800` | 800 × 800 px | WooCommerce product image |
| `ui_avatar_300x300` | 300 × 300 px | Author avatar / user profile |

---

## File Naming Convention

```
[category]_[slug]_[width]x[height].[ext]
```

- `fw` — Full width
- `cs` — Content & Social
- `ui` — UI elements

---

## Image Size Guide

A complete reference for every image type, including technical specs, aspect ratios, file size targets, and usage notes.

### 🖼️ Full Width Images

#### Hero Image
| Property | Value |
|----------|-------|
| Dimensions | 1920 × 1080 px |
| Aspect ratio | 16:9 |
| Target file size | < 300 KB |
| Recommended format | WebP / JPEG |
| Min width | 1200 px |

Full-bleed background behind headline + CTA. Subject should be centre-safe — left/right edges get cropped on mobile.

![Hero Image example](Full%20Width/fw_hero_1920x1080.jpg)

---

#### Page Banner / Inner Header
| Property | Value |
|----------|-------|
| Dimensions | 1600 × 500 px |
| Aspect ratio | ~3.2:1 |
| Target file size | < 150 KB |
| Recommended format | WebP / JPEG |
| Safe zone | Centre 800 px |

Shorter than a hero — used at the top of inner pages. Text overlay is common, so keep the centre area low-contrast.

![Page Banner example](Full%20Width/fw_banner_1600x500.jpg)

---

#### Mobile Hero
| Property | Value |
|----------|-------|
| Dimensions | 768 × 1024 px |
| Aspect ratio | 3:4 |
| Target file size | < 150 KB |
| Recommended format | WebP |
| Usage | srcset swap |

Served via `srcset` on screens under 768 px wide. Portrait crop — subjects must still read clearly at narrow widths.

![Mobile Hero example](Full%20Width/fw_hero-mobile_768x1024.jpg)

---

#### Video Poster Image
| Property | Value |
|----------|-------|
| Dimensions | 1280 × 720 px |
| Aspect ratio | 16:9 |
| Target file size | < 150 KB |
| Recommended format | JPEG / WebP |
| Usage | `poster` attribute |

Shown before the video loads. Embed via the HTML `poster` attribute or WordPress block cover. Should look like a still frame from the video.

![Video Poster example](Full%20Width/fw_video-poster_1280x720.jpg)

---

#### Email Header
| Property | Value |
|----------|-------|
| Dimensions | 600 × 200 px |
| Aspect ratio | 3:1 |
| Target file size | < 100 KB |
| Recommended format | JPEG / PNG |
| Alt text | Mandatory |

Email clients block images by default — alt text must convey the same message as the image. Never embed critical information only in the image.

![Email Header example](Full%20Width/fw_email-header_600x200.jpg)

---

### 📝 Content & Social Images

#### Blog Post Featured Image
| Property | Value |
|----------|-------|
| Dimensions | 1200 × 630 px |
| Aspect ratio | ~1.9:1 |
| Target file size | < 200 KB |
| Recommended format | WebP / JPEG |
| Thumbnail crop | 400 × 300 px |

Also doubles as the OG image when no separate one is set. WordPress generates thumbnails automatically from this size.

![Blog Featured Image example](Content%20-%20Social/cs_blog-featured_1200x630.jpg)

---

#### Open Graph (OG) Image
| Property | Value |
|----------|-------|
| Dimensions | 1200 × 630 px |
| Aspect ratio | 1.91:1 |
| Hard file size limit | 8 MB |
| Recommended format | JPEG / PNG |
| Safe zone | Centre 1000 × 530 px |

Used by Facebook, LinkedIn, and iMessage previews. Text and logos must stay inside the safe zone — platforms crop the outer edges.

![OG Image example](Content%20-%20Social/cs_blog-featured_1200x630.jpg)

---

#### Twitter / X Card
| Property | Value |
|----------|-------|
| Dimensions | 1200 × 675 px |
| Aspect ratio | 16:9 |
| Target file size | < 5 MB |
| Recommended format | JPEG / PNG / WebP |
| Card type | `summary_large_image` |

Set via `twitter:image` meta tag. Use `summary_large_image` card type for full-width display rather than the small square preview.

![Twitter Card example](Content%20-%20Social/cs_twitter-card_1200x675.jpg)

---

#### Social Square / Instagram
| Property | Value |
|----------|-------|
| Dimensions | 1080 × 1080 px |
| Aspect ratio | 1:1 |
| Target file size | < 3 MB |
| Recommended format | JPEG / PNG |
| Alt text | Required |

Square format works across Instagram, Pinterest, and most feed embeds. Great as a shareable asset attached to posts.

![Social Square example](Content%20-%20Social/cs_social-square_1080x1080.jpg)

---

#### Gallery / Photo Album
| Property | Value |
|----------|-------|
| Dimensions | 1200 × 900 px |
| Aspect ratio | 4:3 |
| Target file size | < 400 KB |
| Recommended format | JPEG / WebP |
| Thumbnail size | 300 × 300 px |

Lightbox-ready. Square thumbs for grid display; full 4:3 opens in lightbox. Strip EXIF data before upload.

![Gallery Image example](Content%20-%20Social/cs_gallery_1200x900.jpg)

---

#### Card / Loop Thumbnail
| Property | Value |
|----------|-------|
| Dimensions | 400 × 267 px |
| Aspect ratio | 3:2 |
| Target file size | < 80 KB |
| Recommended format | WebP / JPEG |
| Lazy load | `loading="lazy"` |

Used in post loops, related posts, and category grids. 3:2 is the most versatile — works horizontal or as a near-square with a slight crop.

![Loop Card example](Content%20-%20Social/cs_loop-card_400x267.jpg)

---

### 🔲 UI Elements

#### WooCommerce / Product Image
| Property | Value |
|----------|-------|
| Main image | 800 × 800 px |
| Aspect ratio | 1:1 |
| Thumbnail | 300 × 300 px |
| Target file size | < 200 KB |
| Recommended format | WebP / JPEG |

Square keeps the product grid consistent. WooCommerce crops to the ratio set in Settings → Products.

![Product Image example](UI/ui_product_800x800.jpg)

---

#### Author Avatar
| Property | Value |
|----------|-------|
| Dimensions | 300 × 300 px |
| Aspect ratio | 1:1 (square) |
| Target file size | < 50 KB |
| Recommended format | WebP / PNG |
| Display size | 60–120 px |

Displayed at small sizes but stored large for retina screens. Circular-cropped in most themes — keep the subject centred.

![Author Avatar example](UI/ui_avatar_300x300.jpg)

---

## How to Use

### In a WordPress Theme

Copy the folder into your theme directory:

```
wp-content/themes/your-theme/assets/images/placeholders/
```

Register in `functions.php`:

```php
// Register placeholder images as defaults
function theme_placeholder_image( $type = 'blog-featured' ) {
    return get_template_directory_uri() . '/assets/images/placeholders/' . $type;
}
```

Use in your template:

```php
$placeholder = get_template_directory_uri() . '/assets/images/placeholders/Content - Social/cs_blog-featured_1200x630.webp';
$image = get_the_post_thumbnail_url() ?: $placeholder;
```

### Directly in HTML

```html
<!-- WebP with JPG fallback -->
<picture>
  <source srcset="fw_hero_1920x1080.webp" type="image/webp">
  <img src="fw_hero_1920x1080.jpg" alt="" width="1920" height="1080">
</picture>
```

### For OG / Social Meta

```html
<meta property="og:image" content="/placeholders/Content - Social/cs_blog-featured_1200x630.jpg">
<meta name="twitter:image" content="/placeholders/Content - Social/cs_twitter-card_1200x675.jpg">
```

---

## Format Guide

| Format | Best For |
|--------|----------|
| **WebP** | Primary format for modern browsers — smallest file size |
| **JPG** | Fallback for email clients and older environments |
| **PNG** | Where transparency or lossless quality is needed |

---

## License

These images are released under the [CC0 1.0 Universal Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/).

You can copy, modify, distribute and use the images for free, including for commercial purposes, without asking permission or providing attribution.

---

## Credits

Pattern design inspired by the **Athangudi tile** tradition of Chettinad, Tamil Nadu, India.

Made with ❤️ by [@bombaypirate](https://github.com/bombaypirate)

---

## Contributing

Found a size missing? Have a format request? Open an issue or submit a PR. Additional sizes that would be useful for the WordPress ecosystem are especially welcome.
