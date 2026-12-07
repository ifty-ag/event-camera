# Event Camera

Guests scan a QR code, take photos in their phone browser, and every photo shows up in a shared gallery. No app or sign-up is needed for guests.

- `index.html`: the whole site, with three tabs: **Camera** (take or pick photos), **Gallery** (everyone's photos) and **QR code** (a poster to show or print)
- `config.js`: your settings (event name and Cloudinary details)

The site is hosted on GitHub Pages. Photos are stored in Cloudinary, because GitHub Pages can't receive uploads.

## Setup (about 10 minutes)

1. **Make a free Cloudinary account** at cloudinary.com. On the Dashboard, copy your **Cloud name**.
2. **Make an upload preset.** Go to Settings, then Upload, then Upload presets, then Add upload preset.
   - Set **Signing mode** to **Unsigned**.
   - Optional: set a folder, such as `event`.
   - Save, and copy the preset's **name**.
3. **Allow the gallery list.** Go to Settings, then Security. Under **Restricted image types**, untick **Resource list**, and save. Without this, uploads work but the gallery stays empty.
4. **Edit `config.js`.** Fill in `eventName`, `cloudName` and `uploadPreset`, and commit the change. The site updates in a minute or two.
5. **Print the poster.** Open the live site, go to the **QR code** tab, and tap **Print poster**. You can also show that tab on a screen at the event.

Cloudinary's menus can change. If a setting isn't where these steps say, search Cloudinary's help for "unsigned upload preset" and "resource list".

## Things to know

- **Anyone with the link can upload and see all photos.** Only share the QR code with your guests.
- **Removing a photo:** delete it in Cloudinary's Media Library. It drops out of the gallery within a few minutes.
- **New photos from other guests** can take about a minute to appear, because Cloudinary caches the gallery list. A guest's own photos appear straight away.
- **Free plan limits:** Cloudinary's free plan has a monthly usage allowance. Photos are shrunk to at most 2048 px before upload to save space and data. Check your usage in the Cloudinary dashboard for a big event.
- **For a new event,** change `tag` in `config.js` to start a fresh gallery.
