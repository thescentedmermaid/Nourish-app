# NOURISH — iPhone web app (PWA)

This package is a personal, installable web app starter. It includes a responsive luxury-inspired nutrition dashboard, diary, hydration tracker, rewards points, levels, badges, and a redeemable rewards shop.

## Included
- Food diary with manual calories/macros and optional camera/photo picker
- Daily calorie and macro dashboard
- Hydration tracker
- Points for logging meals, produce, water, check-ins, reflections and trying recipes
- Levels: Seedling, Bloom, Radiant, Flourish, Nourish Royalty
- Achievement badges and a rewards shop with user-defined real-life reward ideas
- Local browser storage and JSON export
- PWA manifest and offline service worker

## Important limitations
- AI food recognition is not connected. The photo picker opens the camera/photo library, but the user must enter or verify nutrition estimates.
- This starter does not include barcode lookup, account login, cloud sync or automatic backups.
- App data stays in the browser storage on this device. Use Export My Data to save a backup.
- Nutrition targets are placeholders (1,800 kcal and 110 g protein) and can be edited in Progress. They are not medical recommendations.
- Points are awarded as a motivational feature. They are not a measure of health or worth.

## Install on iPhone
A PWA needs to be served from an HTTPS website to be installable. A ZIP file opened in Files is not sufficient.

1. Upload the contents of this folder to an HTTPS static hosting service (for example, a GitHub Pages or Netlify site).
2. Open the published HTTPS address in Safari on your iPhone.
3. Tap Share (square with arrow) → Add to Home Screen.
4. Enable “Open as Web App” if iOS presents that option, then tap Add.
5. Launch NOURISH from your Home Screen.

If you don't want to manage hosting, a website-hosting account or deployment service is needed. I can guide you through publishing it from your iPhone.

## Personalizing rewards
Edit the `rewards` array in `index.html` to change reward names, descriptions and point costs. The reward items are suggestions; they do not automatically purchase anything.
