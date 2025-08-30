# Resume Builder

A clean, customizable resume builder with export functionality. Built with HTML, CSS, and JavaScript.

## Features

- Modern, Apple-inspired UI design
- Customizable sections for personal info, summary, experience, education, skills, projects, and languages
- Real-time preview of your resume as you edit
- Profile image upload
- Export to PDF and DOCX formats
- Responsive design

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone the repository or download the source code
2. Navigate to the project directory
3. Install dependencies:
   ```
   npm install
   ```
4. Create an 'uploads' folder in the root directory (if not already present)
5. Start the server:
   ```
   npm start
   ```
6. Open your browser and navigate to `http://localhost:8899`

## Usage

1. Fill in your personal information, including an optional profile picture
2. Add your professional summary
3. Add your work experience, education, skills, projects, and languages
4. Export your resume as PDF or DOCX

## Project Structure

- `server.js` - Express server for serving the application and handling file uploads
- `public/` - Client-side files
  - `index.html` - Main HTML file
  - `css/` - Stylesheets
    - `styles.css` - Main styles
    - `resume.css` - Resume-specific styles
  - `js/` - JavaScript files
    - `main.js` - Main entry point
    - `modules/` - Modular JavaScript components
      - `navigation.js` - Handles section navigation
      - `personalInfo.js` - Personal information functionality
      - `summary.js` - Summary section functionality
      - `experience.js` - Experience section functionality
      - `education.js` - Education section functionality
      - `skills.js` - Skills section functionality
      - `projects.js` - Projects section functionality
      - `languages.js` - Languages section functionality
      - `export.js` - Export functionality
      - `sampleData.js` - Sample data for testing

## Tips

- To see a sample resume, uncomment the `loadSampleData()` line in `main.js`
- PDF export generally provides better formatting than DOCX export
- For best results, use a square image for your profile picture 