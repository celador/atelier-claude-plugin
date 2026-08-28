---
name: bob
description: Use when the user wants to list, inspect, edit, publish, or refresh Atelier sites through the Atelier MCP server, or steer the Hermes Kanban board.
---

# Atelier

Use the Atelier MCP servers for authenticated work on Atelier sites (`bob`) and the Hermes Kanban board (`kanban`).

## Atelier sites (bob server)

Before reading or editing site content, call `list_sites` and use only slugs returned by that tool. Access is scoped by the active Clerk organization and Supabase `org_id`; never infer site access from a user id, email address, or local repository path.

Prefer the page-level, image, and stylesheet tools for normal site work:

- `site_overview`
- `list_pages`
- `read_page`
- `update_page`
- `set_page_layout`
- `list_stylesheets`
- `read_stylesheet`
- `update_stylesheet`
- `add_image`
- `generate_image`
- `publish`
- `refresh_site`

Use raw file tools only when the requested change does not fit a page-level, image, or stylesheet workflow. Keep edits inside the site slug returned by `list_sites`.

### Images

When the user asks to upload, add, attach, or generate an image for an Atelier site:

1. Call `list_sites` and use only a returned slug.
2. Use `add_image` for customer-provided images. Use `generate_image` for prompt-generated images.
3. Treat the returned `image.url` as the source of truth.
4. Use `read_page` and `update_page`, or the content-file tools when available, to place the URL into fields such as `image`, `image_alt`, gallery item `image`, or Markdown body content.
5. Do not try to write binary image data into the site repository.
6. Do not use generic file-write tools for images.

The image tools store media in Cloudflare R2 and return public URLs. They do not edit pages themselves.

## Kanban board (kanban server)

When the user asks to create, list, or steer tasks on the Hermes Kanban board, use the `kanban` MCP server. The board slug is `build`. Only the single owner authorized through Clerk OAuth can update the board.

- List boards/tasks to confirm the current state before creating or moving anything.
- Use the board slug returned by the server's list/board tools; do not invent slugs.

## Opening sites in a browser

When the user asks to open or preview their Atelier site:

1. Call `list_sites`.
2. If exactly one site is returned, use that site's `live_url`.
3. If multiple sites are returned, ask which site to open unless the user named a returned slug.
4. Share the selected `live_url` for the user to open.

Do not guess the site URL from the user's identity or from local repo names. The URL must come from `list_sites` unless the user explicitly gives a URL.