# THE MIDNIGHT SOCIAL 2027

A public, mobile-first New Year celebration website.

## Production
- Live site: https://the-midnight-social-2027.vercel.app
- Vercel project: the-midnight-social-2027
- Timezone for the midnight transition: Asia/Kolkata (IST)

## Product requirements
- Public access for anyone with the link.
- No registration or login. Guests enter with a nickname only.
- Preserve the existing Welcome, Social Lounge, Guestbook, Games, and Memory Wall experiences.
- Keep the cinematic dark visual identity and mobile-first layout.
- Countdown and New Year reveal target: 2027-01-01 00:00:00 IST.

## Locked family-photo background requirement
The family photo supplied by the project owner is an immutable source asset.
- Do not regenerate, retouch, recolour, crop, replace, or otherwise modify the original image.
- Do not alter faces or remove/add people.
- Use the exact original file as the background image.
- Any readability treatment must be a separate CSS overlay layered above the image.
- Preserve the original photo file in the repository as-is once supplied.

## Safe change policy
Make the family-photo background change without removing or rewriting existing features. Verify the build before deploying. Do not replace the current production deployment until the complete app has been checked.

## Environment
The application uses Supabase for shared social content and realtime updates. Keep credentials in Vercel environment variables; never commit secrets. Use a local `.env` file for development and keep it out of Git.
