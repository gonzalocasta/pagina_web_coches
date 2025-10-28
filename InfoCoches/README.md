# InfoCoches Project

InfoCoches is a static informational website dedicated to showcasing various car models. The project includes multiple pages that provide users with detailed information, images, and a contact form.

## Project Structure

```
InfoCoches
├── public
│   ├── index.html          # Home page with basic structure and navigation
│   ├── fichas.html        # Page displaying car models in cards
│   ├── galeria.html       # Gallery page with a grid layout of car photos
│   ├── contacto.html       # Contact page with a simple form
│   ├── assets
│   │   ├── css
│   │   │   └── main.css    # Global styles including typography and responsive design
│   │   └── js
│   │       └── main.js     # JavaScript file (not used in this project)
│   └── data
│       └── fichas.json     # JSON file containing technical data for car models
├── src
│   ├── components
│   │   ├── header.html      # Header component with logo and navigation menu
│   │   └── footer.html      # Footer component with social media links and copyright
│   └── templates
│       └── ficha-card.html  # Template for car technical data cards
├── .gitignore               # Specifies files and directories to be ignored by Git
├── package.json             # npm configuration file (not used in this project)
├── README.md                # Project documentation
└── LICENSE                  # License information for the project
```

## Installation

To set up the project locally, clone the repository and open the `public` directory in your web browser.

```bash
git clone <repository-url>
cd InfoCoches/public
```

## Usage

Simply open the `index.html` file in your web browser to view the homepage. Navigate through the site using the menu links to access the Fichas, Galería, and Contacto pages.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.