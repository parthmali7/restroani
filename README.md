# Anirudha's Kitchen - Authentic Lucknowi Restaurant Website

A modern, responsive restaurant website featuring authentic Lucknowi cuisine with a focus on traditional biryanis and Awadhi dishes.

## 🌟 Features

### Menu Categories
- **Biryanis** (5 varieties)
  - Awadhi Dum Biryani
  - Chicken Lucknowi Biryani
  - Hyderabadi Kachchi Biryani
  - Vegetable Nawabi Biryani
  - Prawn Malabari Biryani

- **Starters** (5 varieties)
  - Galouti Kebab
  - Kakori Kebab
  - Shahi Tukda
  - Tunday Kababi
  - Chicken Seekh Kebab

- **Main Course** (5 varieties)
  - Nihari Gosht
  - Rogan Josh
  - Murgh Korma
  - Paneer Pasanda
  - Dal Makhani

- **Desserts** (5 varieties)
  - Kulfi Falooda
  - Shahi Tukda
  - Gulab Jamun
  - Rabri
  - Phirni

### Functionality
- ✅ Dynamic menu filtering by category
- ✅ Real-time search functionality
- ✅ Responsive mobile-first design
- ✅ Table reservation modal
- ✅ Order modal with quantity controls
- ✅ Smooth scroll navigation
- ✅ Animated card reveals
- ✅ Mobile hamburger menu

## 🎨 Design Features

### Color Palette
- **Primary Gold**: #d4af37 (Royal Lucknowi gold)
- **Deep Maroon**: #800020 (Traditional Awadhi red)
- **Cream**: #faf8f3 (Elegant background)
- **Dark Brown**: #3e2723 (Rich text)
- **Accent Red**: #c41e3a

### Typography
- **Display Font**: Playfair Display (for headings)
- **Body Font**: Crimson Pro (for content)

### Animations
- Fade-in hero content
- Staggered menu card animations
- Floating experience badge
- Smooth hover transitions
- Modal slide-up effects

## 📁 Project Structure

```
anirudhas-kitchen/
│
├── index.html              # Main HTML file
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   ├── script.js          # Main controller
│   ├── dataService.js     # Data fetching service
│   └── renderMenu.js      # Menu rendering logic
├── data/
│   └── menu.json          # Menu items database
├── img/
│   └── img1.png           # About section image
└── assets/
    └── images/            # Menu item images
```

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (for development)

### Installation

1. Clone or download the project files

2. Navigate to the project directory

3. Start a local server:

   **Using Python:**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```

   **Using Node.js (with http-server):**
   ```bash
   npx http-server -p 8000
   ```

   **Using VS Code Live Server:**
   - Install "Live Server" extension
   - Right-click on index.html
   - Select "Open with Live Server"

4. Open your browser and visit:
   ```
   http://localhost:8000
   ```

## 🛠️ Customization

### Updating Menu Items

Edit `data/menu.json`:

```json
{
  "id": 21,
  "name": "Your Dish Name",
  "category": "biryani|starter|main|desserts",
  "price": 399,
  "description": "Description of your dish",
  "image": "/assets/images/your-image.jpg"
}
```

### Changing Colors

Update CSS variables in `css/style.css`:

```css
:root {
    --primary-gold: #d4af37;
    --deep-maroon: #800020;
    /* ... other colors */
}
```

### Modifying Restaurant Info

Update the following in `index.html`:
- Restaurant name and logo (AL)
- Address and contact details
- Social media links
- About section content

## 📱 Responsive Breakpoints

- **Desktop**: 968px and above
- **Tablet**: 640px - 968px
- **Mobile**: Below 640px

## 🔧 Technical Details

### JavaScript Modules
- **ES6 Modules**: Using import/export syntax
- **Async/Await**: For data fetching
- **Event Delegation**: For dynamic menu items
- **Intersection Observer**: For scroll animations

### CSS Features
- **CSS Variables**: For consistent theming
- **Grid & Flexbox**: For responsive layouts
- **CSS Animations**: For smooth transitions
- **Custom Properties**: For dynamic styling

## 🐛 Bug Fixes

### Fixed: Desserts Filter Issue
The original "Parth's Kitchen" had a bug where the desserts filter button had `data-category="dessert"` (singular) while the menu data used `"category": "desserts"` (plural). This has been corrected in Anirudha's Kitchen.

## 📄 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 🤝 Contributing

Suggestions and improvements are welcome! Feel free to:
1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## 📞 Contact

**Anirudha's Kitchen**
- Address: Hazratganj, Lucknow, Uttar Pradesh 226001
- Phone: +91 9876543210
- Email: anirudhaskitchen@gmail.com

## 🙏 Acknowledgments

- Design inspired by traditional Lucknowi Nawabi culture
- Menu items based on authentic Awadhi cuisine
- Built with modern web technologies for optimal performance

---

**Made with ❤️ for authentic Lucknowi cuisine lovers**
