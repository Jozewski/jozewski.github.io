# Portfolio Website - GitHub Pages

## Overview
This is my professional portfolio website built for GitHub Pages, showcasing my skills and experience as a Full-Stack Developer. The site uses modern web technologies and meets requirements for deployment.

## Features

### Interactive Contact Form
- **Client-side validation** with JavaScript
- **Real-time feedback** on form inputs
- **Error handling** with clear user messages
- **mailto: integration** - opens user's email client with pre-filled information
- Validates name, email, subject, and message fields
- Smooth scrolling navigation

### Design System
- **Font**: System font stack (no external libraries)
- **Color Scheme**:
  - Dark backgrounds: #1F2937
  - Light text on dark: #F9FAF8 and #E5E7EB
  - Button/CTA color: #3882F6
  - White backgrounds for content sections
  - Quote section: #E5E7EB background
  - Error states: Red (#EF4444, #DC2626)
  - Success states: Green (#10B981, #065F46)

### Layout Structure
1. **Sticky Header** - Dark background with name as logo and smooth-scroll navigation
2. **Hero Section** - Large heading, subtitle, CTA button, and profile image
3. **About Section** - 4 info cards highlighting journey + stats grid
4. **Quote Section** - Personal mission statement in styled blockquote
5. **Skills Section** - 4 skill categories with technical and professional skills
6. **Experience Section** - Work experience with achievements and tech tags
7. **Contact Section** - Interactive form with validation + contact information grid
8. **Footer** - Simple dark footer with copyright

### Flexbox Implementation
Flexbox is used extensively throughout:
- Header navigation (space-between layout)
- Hero section (side-by-side content and image)
- Info cards (flexible wrapping grid)
- Stats cards (centered flexible row)
- Skills grid (wrapping card layout)
- Contact form and contact grid (flexible layouts)
- Responsive layouts that stack on mobile

### Accessibility Features
- Semantic HTML5 elements (header, nav, section, article, footer)
- ARIA labels and roles for screen readers
- Form validation with aria-required attributes
- Focus states with visible outlines
- Proper heading hierarchy (h1-h4)
- Color contrast ratios meet WCAG AA standards
- Keyboard navigation support
- Error messages with role="alert"

### Responsive Design
- Mobile-first approach
- Breakpoints at 968px, 768px, and 480px
- Flexible layouts that adapt to screen size
- Touch-friendly form inputs (16px font size to prevent zoom on mobile)
- Stacked layouts on mobile devices

## Requirements Met

### GitHub Pages Requirements
✓ Repository is publicly viewable
✓ Contains HTML, CSS, and JS files
✓ Includes README.md file
✓ Displays at proper GitHub Pages URL
✓ No external libraries used (pure vanilla JavaScript, no frameworks)
✓ Website is complete and functional

### Design & Aesthetics
✓ Balanced graphical elements and visuals
✓ Responsive design that scales to window size
✓ Logical page organization
✓ Cohesive CSS elements and color scheme
✓ Professional and polished appearance

## Files Included
- `index.html` - Professional portfolio page with semantic HTML5
- `styles.css` - Complete CSS with design system, Flexbox, and form styles
- `script.js` - Contact form validation and mailto functionality
- `profile-image.png` - Professional profile photo
- `README.md` - Project documentation

## Technical Highlights
- **Pure vanilla JavaScript** - Form validation, DOM manipulation, event handling
- **No external libraries** - Meets academic requirements
- **Modern CSS** with custom properties (CSS variables)
- **Flexbox** for responsive layouts
- **System fonts** - No external font dependencies
- **Client-side form validation** with real-time feedback
- **mailto: integration** for contact functionality
- **WCAG AA compliant** color contrasts
- **Mobile-responsive** design with multiple breakpoints
- **Accessibility features** - ARIA labels, semantic HTML, keyboard navigation
- **Print-friendly** styles

## Contact Form Functionality

The contact form uses JavaScript to:
1. **Validate input fields** in real-time
   - Name: minimum 2 characters, letters only
   - Email: valid email format
   - Subject: 3-100 characters
   - Message: 10-1000 characters

2. **Provide user feedback**
   - Error messages appear below invalid fields
   - Fields highlight in red when invalid
   - Success message shows when form is valid

3. **Handle submission**
   - Constructs a mailto: link with form data
   - Opens user's default email client
   - Pre-fills recipient, subject, and message body
   - Form resets after successful submission

**Note**: This approach requires the user to have an email client configured (Outlook, Mail, Thunderbird, etc.). The form will open their email app with all the information pre-filled.

## Color Contrast Check
All text/background combinations meet WCAG AA standards:
- White text on dark backgrounds: ✓
- Dark text on white backgrounds: ✓
- Dark text on light gray backgrounds: ✓
- White text on blue CTA buttons: ✓
- Error messages (red): ✓
- Success messages (green): ✓

## Browser Compatibility
Works on all modern browsers:
- Chrome/Edge (Version 90+)
- Firefox (Version 88+)
- Safari (Version 14+)
- Mobile browsers (iOS Safari, Chrome Mobile)

**JavaScript Features Used**:
- ES6+ features (arrow functions, template literals, const/let)
- DOM manipulation
- Event listeners
- Form validation API
- encodeURIComponent for URL encoding

