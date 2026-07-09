---
name: seo-image-gen
description: "AI image generation for SEO assets via Gemini. Product photos, lifestyle images, schema diagrams, infographics. Extension mirror - requires separate install."
user-invocable: true
argument-hint: "[use-case] <description>"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# AI Image Generation for SEO (Extension Mirror)

Install via `extensions/image-gen/install.sh` (Unix) or `extensions/image-gen/install.ps1` (Windows).

## Use Cases

### `/seo image-gen product <description>`
Generate product photography for e-commerce:
- Clean white background
- Multiple angles
- Lifestyle context
- IPTC metadata injection for Merchant Center

### `/seo image-gen lifestyle <description>`
Lifestyle/hero images for service pages:
- People using service
- Before/after scenarios
- Team/office authenticity

### `/seo image-gen schema <description>`
Schema/diagram illustrations:
- How-to process flows
- Service architecture
- Comparison charts

### `/seo image-gen infographic <description>`
Data visualization for linkable assets:
- Statistics graphics
- Process timelines
- Industry benchmarks

## Output

- Generated images (WebP + PNG)
- IPTC/XMP metadata injected (Creator, Copyright, Description)
- AI-label metadata (DigitalSourceType: trainedAlgorithmicMedia)
- Responsive variants (400w, 800w, 1200w)
- `<picture>` HTML with AVIF > WebP > JPEG fallback
- Alt text suggestions

## Requirements

- Google Gemini API access (via Vertex AI or AI Studio)
- Image generation model: Imagen 3 / Gemini 2.0 Flash Image
- exiftool for metadata injection

## OpenClaw Adaptation Notes

- Image generation via Google AI APIs
- Metadata injection via exiftool scripts
- Files saved to workspace assets