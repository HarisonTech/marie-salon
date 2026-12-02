Marie Beauty Studio

1. Project Overview

Marie Beauty Studio is a salon website designed to showcase beauty services, hairstyles, nail designs, and other salon offerings. The website provides visitors with information about the salon, available services, pricing, and appointment booking. It also includes a dashboard for administrative management and additional forms to support website operations.

The project focuses on providing a simple, accessible, and responsive experience across desktop, tablet, and mobile devices.

2. Technology Stack

The project uses the following technologies:

Technology| Purpose
HTML5| Website structure and content
CSS3| Styling, layouts, and responsiveness
Vanilla JavaScript| Client-side functionality
Font Awesome| Icons
GitHub Actions| Automated deployment

No build step is required to run the static website.

3. Project Structure

The current project structure is:

marie-salon/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── images/
│   ├── 0000.jpg
│   ├── 1010.jpg
│   ├── 1111 (2).jpg
│   ├── 2222.jpeg
│   └── ... other image assets
│
├── abot.css
├── about.html
├── appoin.css
├── appointment/
├── appointment.html
├── appointment.js
├── dash.css
├── dashboard.html
├── first_program.py
├── fom.css
├── form.html
├── hom.css
├── home.html
├── ind.css
├── index.html
├── pricing.html
├── servic.css
├── services.html
└── README.md

Main directories

- ".github/workflows/" – Contains the GitHub Actions deployment workflow.
- "images/" – Stores salon photographs, hairstyle inspiration, nail designs, and other visual assets.
- "appointment/" – Appointment-related directory; contents to be documented after verification.

CSS files

- "abot.css" – About page styling.
- "appoin.css" – Appointment page styling.
- "dash.css" – Dashboard styling.
- "fom.css" – Form styling.
- "hom.css" – Home page styling.
- "ind.css" – Index page styling.
- "servic.css" – Services page styling.

4. Getting Started

Requirements

- A computer with a modern web browser.
- Git installed on your computer.
- Visual Studio Code (recommended).

Clone the repository

Open your terminal and run:

git clone https://github.com/HarrisonTech/marie-salon.git

Navigate into the project:

cd marie-salon

Run the website

There is no build or installation process required.

You can open "home.html" directly in your browser or use the Live Server extension in Visual Studio Code.

5. Available Pages

Page| File| Purpose
Index| index.html| Website entry page
Home| home.html| Main salon landing page
About| about.html| Salon information
Services| services.html| Beauty services
Pricing| pricing.html| Service pricing
Appointment| appointment.html| Appointment booking
Dashboard| dashboard.html| Administrative dashboard
Form| form.html| Form interface

6. Shared Components

The project documentation requires shared header and footer components.

The expected component placeholders are:

- "#header-placeholder"
- "#footer-placeholder"

The shared JavaScript implementation and injection points should be documented here once the actual shared-component implementation is verified.

7. Appointment Form

The appointment functionality is supported by:

- "appointment.html"
- "appointment.js"
- "appoin.css"

The appointment documentation covers:

- Client information.
- Appointment date and time.
- Selected salon service.
- Form validation.
- WhatsApp integration.



8. Image Guidelines

All website images are stored in the "images/" directory.

Naming conventions

New images should follow these guidelines:

- Use lowercase filenames where practical.
- Use hyphens instead of spaces.
- Use descriptive names.
- Use appropriate image formats such as JPG, JPEG, PNG, and WebP.

Example:

images/
├── braided-hairstyle.jpg
├── nail-design.png
├── salon-interior.jpg
└── beauty-service.jpg

Image optimization

- Compress images before adding them to the project.
- Avoid unnecessarily large image files.
- Use suitable image dimensions for their display areas.
- Provide meaningful alternative text for images in HTML.

9. Deployment

The project uses GitHub Actions for automated deployment.

Deployment workflow:

.github/workflows/deploy.yml

The workflow is responsible for automating the deployment process when the configured GitHub Actions conditions are met.

To deploy changes:

1. Commit your changes.
2. Push them to the configured GitHub repository branch.
3. Open the GitHub Actions tab.
4. Check the deployment workflow status.
5. Verify the published website.

The GitHub Pages configuration and deployment branch should match the repository settings.

10. Scripts and Commands

The project is primarily a static HTML, CSS, and JavaScript website.

There is currently no documented build command or package installation command.

Useful Git commands:

git status
git add .
git commit -m "Update website"
git push origin main

11. Contributing

Contributions and improvements are welcome.

Contribution guidelines

1. Create a new branch for your changes.
2. Use descriptive branch names.
3. Keep HTML, CSS, and JavaScript organized.
4. Test changes on desktop and mobile screens.
5. Submit a pull request for review.

Branch naming examples

feature/appointment-updates
fix/mobile-responsiveness
docs/update-readme
