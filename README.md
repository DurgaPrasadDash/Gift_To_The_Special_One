# A Gift From a Distance - Romantic Website

A time-locked, emotionally immersive romantic website created as a gift. Each page unlocks on its assigned date, creating a week-long journey of love and connection.

## Features

- **Time-Locked Pages**: Pages unlock only on their assigned calendar dates
- **Dreamlike Design**: Soft pastel colors, elegant typography, smooth animations
- **Interactive Elements**: Clickable chocolates, hold-to-hug button, heart-beat animations
- **Audio Experience**: Soft instrumental background music with toggle control
- **Responsive Design**: Beautiful on all devices
- **Smooth Transitions**: Gentle page transitions and micro-interactions

## Setup Instructions

### 1. Add Your Photos

Place your photos in the `assets/` folder with these filenames:

- `ananya-photo.jpg` - Main photo for home page
- `rose-day-photo.jpg` - Photo for Feb 7 (Rose Day)
- `propose-day-photo.jpg` - Photo for Feb 8 (Propose Day)
- `chocolate-day-photo.jpg` - Photo for Feb 9 (Chocolate Day)
- `teddy-day-photo.jpg` - Photo for Feb 10 (Teddy Day)
- `promise-day-photo.jpg` - Photo for Feb 11 (Promise Day)
- `hug-day-photo.jpg` - Photo for Feb 12 (Hug Day)
- `kiss-day-photo.jpg` - Photo for Feb 13 (Kiss Day)
- `valentine-photo-1.jpg` - Photo 1 for Feb 14 (Valentine's Day)
- `valentine-photo-2.jpg` - Photo 2 for Feb 14 (Valentine's Day)
- `valentine-photo-3.jpg` - Photo 3 for Feb 14 (Valentine's Day)

**Photo Recommendations:**
- Use high-quality images (at least 800px width)
- Natural, warm lighting works best
- Photos will be automatically styled with soft filters and glows

### 2. Background Music

✅ **Music is already included!** A royalty-free instrumental track has been downloaded to `assets/music.mp3`.

**If you want to replace it with a more romantic track:**

1. Download a soft instrumental track from:
   - **Pixabay Music** (pixabay.com/music) - Search "romantic piano" or "ambient love"
   - **Pexels Music** (pexels.com/music) - Free romantic background music
   - **YouTube Audio Library** - Free for personal use
   - **Bensound** - Royalty-free romantic tracks

2. Replace `assets/music.mp3` with your downloaded file (keep the same filename)

**Music Recommendations:**
- Soft piano pieces
- Ambient instrumental music
- No vocals (distracting)
- Should loop seamlessly
- Keep volume low (music is set to 30% volume)
- File format: MP3 (recommended)

### 3. Open the Website

Simply open `index.html` in a web browser. The website will:
- Check the current date
- Lock/unlock pages accordingly
- Allow viewing of today's page and all past pages
- Prevent access to future pages with a romantic message

## Page Unlock Schedule

- **Feb 7**: Rose Day
- **Feb 8**: Propose Day
- **Feb 9**: Chocolate Day
- **Feb 10**: Teddy Day
- **Feb 11**: Promise Day
- **Feb 12**: Hug Day
- **Feb 13**: Kiss Day
- **Feb 14**: Valentine's Day (Grand Finale)
- **Feb 15+**: Secret Page (unlocks after Valentine's Day)

## Customization

### Changing Dates

Edit `js/dateControl.js` to change the unlock dates:

```javascript
this.pages = {
    'rose-day.html': new Date('2024-02-07'),
    // ... change dates as needed
};
```

### Changing Text

Each page's content can be edited directly in the HTML files:
- `rose-day.html`
- `propose-day.html`
- `chocolate-day.html`
- etc.

### Changing Colors

Edit CSS variables in `css/style.css`:

```css
:root {
    --pastel-pink: #FFE5E5;
    --warm-cream: #FFF8F0;
    --muted-red: #D4A5A5;
    --soft-lavender: #E8D5E8;
    /* ... */
}
```

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Notes

- The website uses local date/time, so ensure the device's date is set correctly
- Photos are optional - the website will gracefully handle missing images
- ✅ **Music is included** - A royalty-free track is already in `assets/music.mp3`
- All animations are smooth and gentle, respecting the dreamlike aesthetic
- The music plays at 30% volume for a soft, ambient experience

## Technical Details

- Pure HTML, CSS, and JavaScript (no frameworks)
- Uses Google Fonts (Playfair Display, Cormorant, Poppins, Inter, Dancing Script)
- Responsive design with mobile support
- Smooth animations using CSS and JavaScript
- Date-based access control system

---

Created with love, from a distance ❤️

