# Ask Shubh: to do

Things for the real build, after the design is chosen. The `preview/` pages are static mock-ups; none of this exists yet.

## Admin / Shubh's panel: blog writing

When the site becomes functional, add a private admin panel (or a "Shubh's panel") where Shubhdeep can write and publish blogs herself.

- Create, edit, unpublish and delete posts. Fields: title, category, cover image, body, author, date.
- A rich-text editor for the body, like Shicuki's: headings, bold and italic, links, lists, and **images inserted anywhere inside the text** (with an optional caption), not only a cover image.
- Image upload (Cloudinary is the usual choice across these projects), with resizing so large photos don't slow the page.
- Draft and published states, and a preview before publishing.
- The public blog list, the home-page blog preview and each post page (`blog.html`, the home blog section, `post-*.html` in the preview) should all read from these posts instead of the two hard-coded samples.
- The panel needs a login so only Shubh (and whoever she names) can use it.
- Blog likes are saved only in each visitor's own browser for now, so there is no public like count. Real counts need a database table and an API route (one like per visitor, with rate limiting), which can come with the panel.

## Also open

- Real booking calendar and checkout. The preview booking page only sends a WhatsApp message.
- Confirm with Shubh: "500+ readings", "5★ Client Reviews", "3+ years", and the real delivery model (voice note or written in 2–5 days, or live sessions).
- Legal review of the Privacy and Refund pages (still marked as draft templates).
- Replace the sample blog posts and their placeholder text with real articles.
- Confirm the three tile photos and five service-card photos may be published (the repo is public).
- Decide where the contact form and mailing-list messages should go. The preview opens an email.
