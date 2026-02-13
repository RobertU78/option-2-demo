# Book Recommendations Website

A beautiful, responsive book recommendation website recreated from Figma design. Features elegant typography, smooth animations, and a clean layout showcasing curated book selections.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Elegant Typography**: Uses Playfair Display serif font for headings and Lato for body text
- **Smooth Animations**: Scroll-triggered fade-in effects and hover interactions
- **Static Demo**: Placeholder content and links for demonstration purposes
- **Modern CSS**: Grid and Flexbox layouts with CSS custom properties
- **Interactive Elements**: Hover effects, transitions, and smooth scrolling

## Project Structure

```
option-2-demo/
├── index.html              # Main HTML structure
├── styles.css              # All styling and responsive design
├── script.js               # Interactive features and animations
├── assets/
│   ├── books/             # Book cover placeholder images (SVG)
│   └── figma-reference.png # Original Figma design reference
└── README.md              # This file
```

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Grid, Flexbox, and custom properties
- **JavaScript**: Vanilla JS for interactions and animations
- **Google Fonts**: Playfair Display and Lato

## Design Elements

### Color Palette
- Background: `#EFEEE8` (Warm cream/beige)
- Text Dark: `#2B2B2B`
- Text Medium: `#5A5A5A`
- Accent Red: `#C4302B`
- Accent Orange: `#D97540`

### Typography
- **Headings**: Playfair Display (serif)
  - Hero title: 72px
  - Section title: 96px
  - Book titles: 32px
- **Body**: Lato (sans-serif)
  - Regular text: 14-16px
  - Links: 13px

### Layout Sections
1. **Hero Section**: "Read widely." tagline with 5-book showcase
2. **Read Often Section**: Large serif typography statement
3. **Book Recommendations**: Detailed cards for each book with descriptions and purchase links

## Books Featured

1. **Antifragile** by Nassim Nicholas Taleb
2. **Arriving Today** by Christopher Mims
3. **The Art of Learning** by Josh Waitzkin
4. **Atomic Habits** by James Clear
5. **The Box** by Marc Levinson

## Usage

1. Deploy any changes to the Quick site
2. Open the Quick site link to view the website
3. No build process or dependencies required
4. Works offline (fonts loaded from Google Fonts when online)

## Customization

### Replacing Book Covers
Replace the SVG placeholder images in `assets/books/` with actual book cover JPG/PNG images:
- Recommended size: 300x450px (2:3 aspect ratio)
- Format: JPG or PNG
- Keep the same filename structure

### Updating Content
- Edit book titles, authors, and descriptions in `index.html`
- Update purchase links by replacing `href="#"` with actual URLs
- Modify colors in `:root` CSS variables in `styles.css`

### Adjusting Layout
- Container width: Change `max-width` in `.container` class
- Spacing: Adjust padding values in section classes
- Responsive breakpoints: Modify `@media` queries at bottom of `styles.css`

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Lightweight: ~50KB total (excluding images)
- No external dependencies beyond Google Fonts
- Optimized CSS with minimal reflows
- Efficient JavaScript with requestAnimationFrame

## Future Enhancements

Potential improvements for a production version:
- Real book data from an API
- Functional purchase links to Amazon/bookstores
- Search and filter functionality
- User reviews and ratings
- Reading list/wishlist feature
- Dark mode toggle
- Accessibility improvements (ARIA labels, keyboard navigation)

## License

This is a demonstration project created for design mockup purposes.

## Credits

Design recreated from Figma mockup. Book cover placeholders are SVG representations and should be replaced with actual cover images for production use.
