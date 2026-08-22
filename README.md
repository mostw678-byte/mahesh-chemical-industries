# Mahesh Chemical Industries website

This is a Cloudflare Worker implementation of the Mahesh Chemical Industries B2B website. It serves the public website and an owner-only content-management interface at `/admin`.

## What the owner can change

After signing into `/admin`, the owner can edit company information, homepage content, SEO metadata, products, applications, FAQs, images, the brochure link, and the complete content record. Images and PDF brochures uploaded through the admin panel are stored in the bound Cloudflare KV namespace. Public visitors have no editing or upload endpoints.

## Required Cloudflare bindings

The deployed Worker needs:

- `CMS`: a Cloudflare KV namespace for website content and owner-uploaded media
- `ADMIN_PASSWORD_HASH`: secret containing the SHA-256 hash of the owner password
- `AUTH_SECRET`: secret used to sign the eight-hour secure admin session

The initial hero image is tracked in `assets/mahesh-lime-hero.png` and referenced from this repository's public raw URL. It can be replaced from the admin panel after launch.

## Deployment

The Codex build process creates the KV namespace, secure secrets, and Worker deployment in the linked Cloudflare account. For future source changes, deploy `src/worker.js` with the same binding and secrets.

