# Editable Wedding Invitation Website

A dependency-free, mobile-first wedding invitation starter inspired by the flow of premium online invitation sites.

## Fast customization

Edit **`config.js`** for almost everything:
- Couple names and parents
- Wedding date and display date
- Ceremony / reception details
- Google Maps links
- Story timeline
- Gallery image paths
- Gift / registry details
- Closing text and hashtag
- Colors

Replace the placeholder files in **`assets/`** with your own JPG/PNG/WebP photos and update the `gallery` paths in `config.js`. For the cover/hero/portraits/closing images, either reuse the same filenames (`photo-1.svg`, etc.) or edit the image paths near the relevant CSS classes in `styles.css`.

## Guest personalization

Append `?to=Guest%20Name` to the URL. Example:

`https://yourdomain.com/?to=Maria%20Rossi`

The guest name will appear on the cover and prefill RSVP/wish forms.

## RSVP and wishes

The included version works immediately on any static host. RSVP responses and wishes are stored in the visitor's **browser localStorage**, making this suitable as a functioning frontend/demo without a backend.

For a real public wedding site where you need responses from all guests in one place, connect the form submission functions in `app.js` to Supabase, Firebase, Airtable, Formspree, Netlify Forms, or your own API. Search for `setupForms()` to replace the localStorage calls.

## Music

The music button uses a soft Web Audio synthesized ambient chord, so no copyrighted audio asset is bundled. Replace `toggleMusic()` with an `<audio>` element if you have a licensed song file.

## Run locally

You can double-click `index.html`, or run a tiny local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy

### Netlify
Drag the entire `wedding-invitation` folder into Netlify Drop.

### Vercel
Create a new static project and upload/push this folder. No build command is required.

### GitHub Pages
Push these files into a repository and enable Pages from the repository settings.

## Files

- `index.html` — semantic page structure
- `styles.css` — all layout, typography, responsive styling, and image slots
- `config.js` — editable wedding content/configuration
- `app.js` — countdown, RSVP, wishes, gallery, music, sharing, calendar files, animations
- `assets/` — replaceable photo placeholders

## Notes

- Calendar buttons create downloadable `.ics` events.
- Map buttons use the URLs from `config.js`.
- The share button uses the native Share API where supported and falls back to copying the URL.
- Modern browsers intentionally restrict autoplay; music starts only after the visitor taps the music control.
