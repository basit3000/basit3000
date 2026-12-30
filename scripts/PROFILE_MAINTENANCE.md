# Profile maintenance

The profile is rendered by GitHub from the root README. Keep essential project
descriptions and links as text so the page works without image services.

## Profile presentation

- Main content uses native headings, links, and lists that wrap on mobile.
- Keep the visual identity: animated intro, badges, skill icons, project SVGs,
  stats, contribution snake, and live dashboard are visible without expanding
  panels. Dark/light stats use `<picture>`; live widgets keep `www` API URLs.
- Project cards have short text captions and direct setup links. Keep these
  alongside the SVGs rather than replacing the visuals with text.
- Contact buttons are local SVGs in `assets/buttons/`, with a shared 176 × 44
  size, readable labels, and descriptive image alt text. Use native links around
  them; keep the contact address below as a plain-text fallback.
- Existing card and Steam generation jobs remain available.

## Suggested account-level follow-up

The GitHub sidebar bio and native pinned repositories are account settings, not
README content. A more specific bio would be: “Backend developer building Python
APIs, automation, and integrations.” Consider pinning Spotify True Random, Job
Scout, MAL to Notion, Django Setup Script, Diet Analysis, and trainapplication to
align the native pins with the work highlighted in the README.
