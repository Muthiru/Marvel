# 🦸 Favorite Marvel Characters

A responsive Bootstrap-based website showcasing the most popular characters from the Marvel Cinematic Universe.

![Marvel Universe](https://img.shields.io/badge/Marvel-Universe-ED1D24?style=for-the-badge&logo=marvel&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## 📖 About

This project is a fan-made website dedicated to the heroes and villains of the Marvel Cinematic Universe. It features character information, an image gallery, filming locations, and more — all built with Bootstrap 5 for a fully responsive experience.

## ✨ Features

### 🏠 Home Page
- Hero section with animated background
- Responsive table displaying Marvel characters with:
  - Character Name & Alias
  - Type (Hero/Villain) badges
  - Movie/Series appearances
  - Status (Alive/Deceased) indicators
- Quick stats section

### 👥 Characters Details
- Bootstrap card components for each character
- Character images with hover effects
- Real names and aliases
- Detailed descriptions and backstories
- Power/ability tags

### 🖼️ Gallery
- Auto-sliding Bootstrap carousel
- Manual navigation controls
- Carousel indicators
- Additional photo grid section
- MCU Phases timeline

### 🗺️ Map
- Embedded Google Maps
- Featured MCU filming locations
- Location information cards
- Iconic places from the movies

### 📧 Contact
- Fully functional contact form
- Contact information cards
- Social media links
- FAQ accordion section
- Newsletter signup option

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom styling and animations
- **Bootstrap 5.3** - Responsive framework
- **Bootstrap Icons** - Icon library
- **Google Fonts** - Bebas Neue & Roboto fonts
- **Google Maps** - Embedded maps

## 🎨 Bootstrap Components Used

| Component | Usage |
|-----------|-------|
| `navbar` | Responsive navigation menu |
| `container` | Content wrapper |
| `row` & `col` | Grid layout system |
| `table` | Character database |
| `card` | Character information |
| `carousel` | Image slider |
| `form` | Contact form |
| `btn` | Call-to-action buttons |
| `accordion` | FAQ section |
| `badge` | Status indicators |

## 📁 Project Structure

```
rev/
├── index.html          # Home page with character table
├── characters.html     # Character details with cards
├── gallery.html        # Image carousel and gallery
├── map.html            # Marvel locations map
├── contact.html        # Contact form and info
├── css/
│   └── style.css       # Custom Marvel-themed styles
└── README.md           # Project documentation
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required (Bootstrap is loaded via CDN)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/favorite-marvel-characters.git
   ```

2. **Navigate to the project folder**
   ```bash
   cd favorite-marvel-characters
   ```

3. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Using Python
     python3 -m http.server 8080
     
     # Using Node.js
     npx serve
     ```

4. **Visit the website**
   ```
   http://localhost:8080
   ```

## 📱 Responsive Design

The website is fully responsive and optimized for:
- 📱 Mobile devices (< 576px)
- 📱 Tablets (576px - 992px)
- 💻 Desktops (> 992px)

## 🎨 Color Scheme

| Color | Hex | Usage |
|-------|-----|-------|
| Marvel Red | `#ED1D24` | Primary accent color |
| Dark Red | `#B91C1C` | Hover states |
| Marvel Black | `#151515` | Background |
| Gold | `#FFD700` | Highlights |
| Silver | `#C0C0C0` | Secondary text |

## 📸 Screenshots

### Home Page
The home page features a hero section and a responsive table with all Marvel characters.

### Character Cards
Each character has a detailed card with image, description, and power tags.

### Gallery Carousel
An auto-sliding carousel showcases iconic moments from MCU movies.

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-character`)
3. Commit your changes (`git commit -m 'Add new character'`)
4. Push to the branch (`git push origin feature/new-character`)
5. Open a Pull Request

## 📄 License

This project is for educational purposes only. 

**Disclaimer:** This is a fan-made website and is not affiliated with Marvel Entertainment, LLC. All character names, images, and related content are trademarks of Marvel Entertainment, LLC.

## 👨‍💻 Author

Created with ❤️ by a Marvel fan

---

<p align="center">
  <i>"With great power comes great responsibility."</i> - Uncle Ben
</p>
