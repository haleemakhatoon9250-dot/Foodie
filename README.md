# Bella Vista Restaurant Website

A fully responsive, modern restaurant website built with HTML, CSS, and JavaScript. Features include interactive navigation, dynamic menu system, image gallery with lightbox, reservation system, and smooth animations.

## 🚀 Features

### Core Functionality

- **Responsive Design**: Mobile-first approach with breakpoints for mobile, tablet, and desktop
- **Sticky Navigation**: Auto-hiding header with smooth scroll navigation
- **Interactive Menu**: Tabbed menu system with category filtering
- **Image Gallery**: Lightbox functionality with keyboard navigation
- **Reservation System**: Form validation and local storage integration
- **Contact Forms**: Multi-step validation with user feedback
- **Testimonials Slider**: Auto-rotating customer reviews
- **Scroll Animations**: Fade-in and slide effects on scroll

### Design Features

- **Modern UI**: Clean, elegant design with gold accent colors
- **Typography**: Playfair Display for headings, Lora for body text
- **Animations**: Smooth transitions and hover effects
- **Loading Screen**: Animated spinner on page load
- **Back to Top**: Smooth scroll to top functionality
- **Notification System**: Toast notifications for user actions

### Technical Features

- **Form Validation**: Real-time validation with error messages
- **Local Storage**: Saves reservation data locally
- **Keyboard Navigation**: Full keyboard accessibility
- **Performance**: Lazy loading and optimized images
- **Cross-browser**: Compatible with all modern browsers

## 📁 Project Structure

```
foodie website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## 🎨 Design System

### Color Palette

- **Primary Gold**: #d4af37
- **Secondary Gold**: #ffd700
- **Dark Text**: #2c2c2c
- **Light Text**: #666
- **Background**: #f8f9fa
- **White**: #ffffff

### Typography

- **Headings**: Playfair Display (Google Fonts)
- **Body Text**: Lora (Google Fonts)
- **Icons**: Font Awesome 6.0.0

### Layout

- **Container**: Max-width 1200px with responsive padding
- **Grid System**: CSS Grid and Flexbox
- **Breakpoints**: 768px (tablet), 480px (mobile)

## 🛠️ Technologies Used

- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Flexbox, Grid, animations, and responsive design
- **JavaScript (ES6+)**: Modern JavaScript with modules
- **Font Awesome**: Icon library
- **Google Fonts**: Typography

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: 480px - 767px
- **Small Mobile**: Below 480px

## 🚀 Getting Started

1. **Clone or Download** the project files
2. **Open** `index.html` in a web browser
3. **No build process required** - runs directly in browser

### Local Development

```bash
# Navigate to project directory
cd "foodie website"

# Open in browser (any method)
open index.html
# or
python -m http.server 8000
# or
npx serve .
```

## 📋 Sections Overview

### 1. Header/Navigation

- Restaurant logo
- Navigation menu with smooth scroll
- Mobile hamburger menu
- Sticky header on scroll

### 2. Hero Section

- Full-screen background image
- Call-to-action buttons
- Parallax scrolling effect

### 3. About Section

- Restaurant story
- Chef introduction
- Image and text layout

### 4. Menu Section

- Category tabs (Starters, Mains, Desserts, Drinks)
- Interactive menu items
- Add to cart functionality
- Price display

### 5. Special Dishes

- Featured items with badges
- Hover effects
- Click interactions

### 6. Gallery

- Grid layout with images
- Lightbox functionality
- Keyboard navigation (arrow keys, escape)

### 7. Testimonials

- Auto-rotating slider
- Star ratings
- Customer photos and info

### 8. Reservation Form

- Form validation
- Date/time picker
- Local storage integration
- Success notifications

### 9. Contact Section

- Contact information
- Interactive map placeholder
- Contact form with validation

### 10. Footer

- Social media links
- Quick navigation
- Contact information
- Opening hours

## 🎯 Key Features Explained

### Navigation System

- **Smooth Scrolling**: Clicking nav links smoothly scrolls to sections
- **Active States**: Current section is highlighted in navigation
- **Mobile Menu**: Hamburger menu for mobile devices
- **Sticky Header**: Header becomes opaque on scroll

### Menu System

- **Category Tabs**: Switch between menu categories
- **Interactive Items**: Hover effects and click interactions
- **Add to Cart**: Simulated cart functionality with notifications
- **Responsive Grid**: Adapts to different screen sizes

### Gallery Lightbox

- **Click to Open**: Click any gallery image to open lightbox
- **Navigation**: Previous/next buttons and keyboard arrows
- **Close Options**: Click outside, close button, or Escape key
- **Smooth Transitions**: Fade in/out animations

### Form Validation

- **Real-time Validation**: Immediate feedback on form errors
- **Required Fields**: Name, email, phone validation
- **Date Restrictions**: Future dates only for reservations
- **Error Messages**: Clear, helpful error messages
- **Success Feedback**: Confirmation notifications

### Scroll Animations

- **Intersection Observer**: Efficient scroll-based animations
- **Fade Effects**: Elements fade in as they enter viewport
- **Staggered Animation**: Sequential animation delays
- **Performance Optimized**: Minimal impact on scroll performance

## 🔧 Customization

### Colors

Update the CSS custom properties in `styles.css`:

```css
:root {
  --primary-gold: #d4af37;
  --secondary-gold: #ffd700;
  --dark-text: #2c2c2c;
  --light-text: #666;
}
```

### Content

- **Restaurant Name**: Update in HTML and CSS
- **Menu Items**: Modify the menu section in HTML
- **Images**: Replace with your restaurant photos
- **Contact Info**: Update address, phone, email
- **Social Links**: Add your social media URLs

### Styling

- **Fonts**: Change Google Fonts in HTML head
- **Layout**: Modify grid and flexbox properties
- **Animations**: Adjust transition durations and effects
- **Colors**: Update the color scheme throughout

## 📱 Browser Support

- **Chrome**: 60+
- **Firefox**: 55+
- **Safari**: 12+
- **Edge**: 79+
- **Mobile Browsers**: iOS Safari, Chrome Mobile

## 🚀 Performance

- **Optimized Images**: Compressed and responsive images
- **Lazy Loading**: Images load as needed
- **Efficient Animations**: CSS transforms and opacity
- **Minimal JavaScript**: Lightweight and fast
- **Cached Resources**: Fonts and icons cached

## 🎨 Design Principles

- **Mobile First**: Designed for mobile, enhanced for desktop
- **Accessibility**: Keyboard navigation and screen reader support
- **Performance**: Fast loading and smooth animations
- **User Experience**: Intuitive navigation and clear feedback
- **Visual Hierarchy**: Clear content structure and flow

## 📞 Support

For questions or issues:

1. Check the browser console for errors
2. Ensure all files are in the same directory
3. Verify internet connection for fonts and icons
4. Test in different browsers and devices

## 🔄 Future Enhancements

- **Online Ordering**: Integration with payment systems
- **Admin Panel**: Content management system
- **Database**: Backend integration for reservations
- **Email Notifications**: Automated confirmation emails
- **Multi-language**: Internationalization support
- **SEO Optimization**: Meta tags and structured data

## 📄 License

This project is open source and available under the MIT License.

---

**Built with ❤️ for the restaurant industry**
