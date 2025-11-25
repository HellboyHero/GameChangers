# Game Changers - Marketing & Creative Agency Website

**Where Creativity Meets Competition**

A modern, responsive website for Game Changers marketing and creative agency, featuring interactive animations, dynamic filtering, and a professional design system.

## 📁 Project Structure

```
game_changer/
├── index.html              (Home page - Complete with flip cards)
├── about.html              (About page - Complete with value cards)
├── services.html           (Services page - Complete with carousels)
├── portfolio.html          (Portfolio page - Complete with checkbox filters)
├── contact.html            (Contact page - Complete with form)
├── case-studies.html       (Case studies page)
├── privacy.html            (Privacy policy page)
├── why-digital.html        (Why digital page)
├── css/
│   └── style.css          (Complete - Brand colors, animations, responsive)
├── js/
│   └── script.js          (Complete - All functionality, carousels, filters)
└── assets/
    ├── images/
    │   ├── GCC.jpg        (Main logo)
    │   ├── innovation.jpg
    │   ├── partnership.jpeg
    │   ├── datadriven.jpg
    │   ├── excellence.jpeg
    │   ├── transperancy.jpg
    │   ├── passion.jpg
    │   ├── dm1.jpg - dm7.jpeg (Portfolio images)
    │   ├── mobile.jpeg
    │   ├── socialmedia.jpeg
    │   └── videomaketing.jpeg
    └── icons/
```

## ✨ Key Features

### 🎨 Design & Styling
- **Brand Colors**: Professional color palette with CSS variables
  - Yellow (CTAs): `#F6E600`
  - Green (Primary): `#0F6B3F`
  - Green Dark: `#0A4A2C`
- **Typography**: Montserrat (headings) + Inter (body)
- **Dark/Light Mode**: Toggle with localStorage persistence
- **Responsive Design**: Mobile-first approach, fully responsive

### 🎭 Interactive Animations

#### Service Cards (Home Page)
- **Flip Animation**: 360-degree 3D flip on hover
- **Front & Back Faces**: Front shows description, back shows feature list
- **Yellow & White Icons**: Attractive gradient icons with shimmer effect

#### Marketing Services (Services Page)
- **Clockwise Rotation**: 360-degree clockwise rotation on hover
- **Auto-scroll Carousel**: Automatically moves through cards

#### Creative Services (Services Page)
- **360-Degree Flip**: 3D flip animation on hover (rotateY)
- **Auto-scroll Carousel**: Automatically moves through cards

#### Value Cards (About Page)
- **Circular Image Logos**: Custom images for each value
- **Auto-scroll Carousel**: Continuous automatic movement
- **Hover Effects**: Smooth transitions and scaling

### 📊 Portfolio Features
- **Checkbox Filter Sidebar**: Left-side filter panel with checkboxes
- **Multi-select Filtering**: Select multiple categories simultaneously
- **Smooth Animations**: Fade and scale transitions
- **Image Portfolio**: Real images for all portfolio items

### 🎯 Other Features
- **Sticky Navbar**: Shrinks on scroll
- **Preloader**: Logo animation on page load
- **Animated Counters**: Stats animate when scrolled into view
- **Testimonials Carousel**: Auto-playing with pause on hover
- **Scroll Reveal**: Vanilla JS animations (no external libraries)
- **Form Validation**: Contact form with validation
- **Smooth Scroll**: Anchor link navigation

## 🚀 How to Run Locally

### Option 1: VS Code Live Server (Recommended)

1. Open VS Code in the project directory
2. Install "Live Server" extension if not already installed
3. Right-click on `index.html`
4. Select "Open with Live Server"
5. Browser will open automatically at `http://127.0.0.1:5500/index.html`

### Option 2: Python HTTP Server

```bash
# Python 3
python -m http.server 8000

# Then open: http://localhost:8000/index.html
```

### Option 3: Node.js http-server

```bash
# Install globally
npm install -g http-server

# Run in project directory
http-server -p 8000

# Then open: http://localhost:8000/index.html
```

### Option 4: Direct Browser

Simply double-click `index.html` to open in your default browser (some features may be limited).

## 📄 Pages Overview

### 🏠 Home Page (`index.html`)
- Hero section with animated logo
- Service cards with flip animations
- Statistics section with animated counters
- Portfolio preview (6 items)
- Testimonials carousel
- Contact CTA section

### ℹ️ About Page (`about.html`)
- Company mission and vision
- Core values carousel with image logos:
  - Innovation (innovation.jpg)
  - Partnership (partnership.jpeg)
  - Results-Driven (datadriven.jpg)
  - Excellence (excellence.jpeg)
  - Transparency (transperancy.jpg)
  - Passion (passion.jpg)
- Team section
- Auto-scrolling carousel

### 🛠️ Services Page (`services.html`)
- Marketing Services carousel (clockwise rotation on hover)
- Creative Services carousel (360-degree flip on hover)
- Detailed service descriptions
- Auto-scrolling carousels

### 🎨 Portfolio Page (`portfolio.html`)
- Left sidebar with checkbox filters
- Portfolio grid with real images:
  - Digital Marketing (dm3.jpg)
  - Brand Identity (dm5.jpeg)
  - Social Media (socialmedia.jpeg)
  - Web Development (dm6.jpg)
  - SEO & Content (dm7.jpeg)
  - Video Marketing (videomaketing.jpeg)
- Multi-select filtering
- Smooth animations

### 📧 Contact Page (`contact.html`)
- Contact form with validation
- Contact information cards
- Map integration (if configured)
- WhatsApp float button
- Call float button

## 🎨 Brand Colors

All colors are defined as CSS variables in `css/style.css`:

- **Yellow (CTAs)**: `#F6E600` - `--gc-yellow`
- **Green (Primary)**: `#0F6B3F` - `--gc-green`
- **Green Dark (Hover)**: `#0A4A2C` - `--gc-green-dark`
- **Text**: `#111111` - `--gc-text`
- **Muted**: `#6B7280` - `--gc-muted`
- **White**: `#FFFFFF` - `--gc-white`

## 🖼️ Image Assets

### Logo & Branding
- `GCC.jpg` - Main logo used throughout the site

### Value Card Images
- `innovation.jpg` - Innovation value card
- `partnership.jpeg` - Partnership value card
- `datadriven.jpg` - Results-Driven value card
- `excellence.jpeg` - Excellence value card
- `transperancy.jpg` - Transparency value card
- `passion.jpg` - Passion value card

### Portfolio Images
- `dm1.jpg` - Portfolio item 1
- `dm2.jpg` - Portfolio item 2
- `dm3.jpg` - Digital Marketing portfolio
- `dm5.jpeg` - Brand Identity portfolio
- `dm6.jpg` - Web Development portfolio
- `dm7.jpeg` - SEO & Content portfolio
- `mobile.jpeg` - Mobile App portfolio
- `socialmedia.jpeg` - Social Media portfolio
- `videomaketing.jpeg` - Video Marketing portfolio

## 🎯 Key Functionalities

### Carousel Features
- **Auto-scroll**: All carousels automatically move through items
- **Manual Navigation**: Arrow buttons for manual control
- **Touch/Swipe Support**: Mobile-friendly swipe gestures
- **Pause on Hover**: Carousels pause when user hovers
- **Responsive**: Adapts to different screen sizes

### Filter System
- **Checkbox-based**: Multiple selections allowed
- **"All Projects" Toggle**: Automatically manages other checkboxes
- **Smooth Animations**: Fade and scale transitions
- **Sticky Sidebar**: Filter panel stays visible while scrolling

### Animation Effects
- **Service Card Flip**: 3D flip animation (360 degrees)
- **Rotation Effects**: Clockwise and counter-clockwise rotations
- **Scroll Reveal**: Elements animate into view
- **Hover Effects**: Interactive hover states throughout

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern CSS with variables, animations, and flexbox/grid
- **JavaScript (ES6)**: Vanilla JS, no frameworks
- **Bootstrap 5**: UI components and grid system
- **Bootstrap Icons**: Icon library
- **Google Fonts**: Montserrat & Inter fonts

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Troubleshooting

### Common Issues

**Logo/Images not showing?**
- Check that image files exist in `assets/images/` directory
- Verify file names match exactly (case-sensitive)
- Clear browser cache (Ctrl+F5 or Cmd+Shift+R)

**Styles not loading?**
- Ensure `css/style.css` path is correct
- Check browser console for 404 errors
- Verify file structure matches project structure

**JavaScript not working?**
- Check browser console for errors
- Ensure `js/script.js` is loaded
- Verify no JavaScript errors in console

**Animations too fast/slow?**
- Check `prefers-reduced-motion` in browser settings
- Adjust animation durations in CSS if needed

**Carousel not auto-scrolling?**
- Check browser console for JavaScript errors
- Verify carousel elements exist in HTML
- Ensure JavaScript is fully loaded

## 📝 Development Notes

1. **No Build Step**: Pure HTML/CSS/JS - no compilation needed
2. **No External Dependencies**: All animations and functionality use vanilla JavaScript
3. **Responsive First**: Mobile-first design approach
4. **Accessibility**: ARIA labels, semantic HTML, keyboard navigation support
5. **Performance**: Optimized images, efficient CSS, minimal JavaScript

## 🔄 Recent Updates

- ✅ Service cards with 360-degree flip animations
- ✅ Marketing services with clockwise rotation
- ✅ Creative services with 3D flip effects
- ✅ Portfolio filtering with checkbox sidebar
- ✅ Value cards with custom image logos
- ✅ Auto-scrolling carousels
- ✅ All portfolio items with real images
- ✅ Yellow & white gradient icons with shimmer
- ✅ Compact padding for service cards
- ✅ Responsive design improvements

## 📞 Support

For issues or questions about this project, please check:
- Browser console for errors
- File paths and naming conventions
- Image file locations in `assets/images/`

---

**Built with ❤️ using HTML5, CSS3, JavaScript (ES6), and Bootstrap 5**

**Game Changers - Where Creativity Meets Competition**
