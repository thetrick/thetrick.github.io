# toddghetrick.com

Personal site for Todd G. Hetrick — engineering leader, Winston-Salem, NC.

Single self-contained `index.html`: HTML shell, embedded CSS, and a small vanilla-JS renderer driven by one `profile` object. No build step, no dependencies, no framework.

## View locally

Open `index.html` directly in a browser:

```sh
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

Fonts load from the Google Fonts CDN, so an internet connection is required for the intended typography.

## Editing

- **Content** (name, role, timeline, capabilities, credentials, links): edit the `profile` object inside the `<script>` block near the bottom of `index.html`. The page re-renders entirely from that object.
- **Theme** (colors, max width): edit the CSS custom properties in `:root` at the top of the `<style>` block.
- **Layout / structure**: rarely needs touching; the component CSS below `:root` covers masthead, thesis, timeline, capabilities, credentials, and footer.

## License

All rights reserved.
