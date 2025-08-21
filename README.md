Laravel Portfolio Website
Project Overview
This is a personal portfolio website built with Laravel, showcasing a clean and simple design with static content. The website includes five main pages: Home, About, Projects, Contact, and Blog. It uses Laravel's Blade templating engine with a master layout for consistent design across pages.
Features

Home Page: Displays a welcome message and introduction.
About Page: Contains a short bio.
Projects Page: Lists static project details.
Contact Page: Includes a simple contact form (static, no backend submission).
Blog Page: Displays static blog posts.
Responsive design using Tailwind CSS (optional, included in layout).
Master layout for consistent navigation and styling.

Setup Instructions

Prerequisites:

PHP >= 8.1
Composer
Laravel CLI
Node.js and npm (for Tailwind CSS, optional)


Installation:
# Clone the repository (if applicable)
git clone <repository-url>
cd portfolio-website

# Install PHP dependencies
composer install

# Install Node.js dependencies (for Tailwind CSS, if used)
npm install
npm run build

# Copy .env.example to .env
cp .env.example .env

# Generate application key
php artisan key:generate

# Run the development server
php artisan serve


Access the Website:

Open http://localhost:8000 in your browser.


## Project Structure
```
portfolio-website/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── PortfolioController.php
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   └── app.blade.php
│   │   ├── home.blade.php
│   │   ├── about.blade.php
│   │   ├── projects.blade.php
│   │   ├── contact.blade.php
│   │   └── blog.blade.php
├── routes/
│   └── web.php
├── public/
│   └── css/
│       └── app.css (if using Tailwind CSS)
├── README.md
```
Running the Application

Start the Laravel development server: php artisan serve
Visit http://localhost:8000 to view the website.
Navigate to /home, /about, /projects, /contact, or /blog to access respective pages.
