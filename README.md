# Climacore website (rebuild)
Static site (HTML/CSS/JS). Open `index.html` to preview, or deploy the folder (Vercel config in `vercel.json`).

**Content source:** everything factual comes from climacoreair.com (contact details, license no., 16 counties, services, FAQs, prices quoted there, reviews, blog posts, financing and membership details). Nothing is invented.
- Contact form = Climacore's own Jotform (embedded on `contact.html`). Online booking = their Housecall Pro link. Financing = CoolNow™. Membership = Cool Club. Terms, Privacy, the Cool Club plans, the cost calculator and the three blog articles now live inside this site (no links back to climacoreair.com). Only third-party tools link out: Housecall Pro (booking), Jotform (contact form, calculator, membership sign-up), CoolNow™ (financing), Facebook and Instagram.
- Edit copy or company details in `tools/build_site.py`, then run `python3 tools/build_site.py` to regenerate all pages. Phone number also lives in `js/main.js` (`SITE`).
- Logo and blog/van photos load from climacoreair.com; if unreachable they fall back to a text wordmark / local illustrations. For reliability, save the logo and photos into `assets/` and point the build script at them.
- Illustrations in `assets/images/` are generic vector art (`tools/make_images.py`); replace with real project photos when available.

## Mobile testing
Tested in emulated phones (320, 360, 375, 390, 412, 430 px wide, touch enabled): no horizontal overflow on any of the 21 pages, tap targets at least 28px (arrows and buttons 44px+), real touch swipes on the carousel. Do not hide overflow on `html`/`body` to "fix" sideways scrolling; it masks the problem on phones. Fix the element that causes it (the 3D carousel is clipped by `#spaces{overflow:hidden}`).
The site uses relative links, so it works on GitHub Pages (including project sub-folders) and on Vercel.
