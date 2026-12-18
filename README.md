React Job Cards
A simple job listing UI built with React and Vite. The project displays job openings from ten sample companies using reusable cards and a responsive Flexbox layout.
Features
- Reusable job card component
- Dynamic rendering of job listings using JavaScript's map() method
- Data passed from the parent component to the child component using props
- Company logo, company name, posting date, job title, employment type, experience level, hourly pay and location
- Save and Apply Now button UI
- Responsive card wrapping using CSS Flexbox
- Minimal dark background with rounded white cards
Technologies Used
- React.js
- JavaScript (ES6+)
- HTML / JSX
- CSS3
- Vite
- Lucide React (icons)
Project Structure
Cards_Project/
├── public/
│   └── amazon.png
├── src/
│   ├── components/
│   │   └── card.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md
Getting Started
Open the project folder in VS Code. Make sure Node.js and npm are installed.

Install the project dependencies:
npm install
Start the development server:
npm run dev
Open the local URL shown in the terminal (usually http://localhost:5173).
How It Works
1. The jobOpenings array in App.jsx stores sample job details.
2. The map() method iterates over the array and creates a Card component for every job.
3. Props pass each job's details to the reusable Card component.
4. CSS Flexbox arranges the cards and wraps them onto new rows as needed.
Concepts Learned
- React functional components
- Component reusability and props
- Arrays, objects and the JavaScript map() method
- Dynamic list rendering and React keys
- JSX syntax
- CSS Flexbox and responsive layouts
Future Improvements
- Add job search and filters
- Add working Save and Apply Now actions
- Store saved jobs using localStorage
- Connect the UI to a real job listings API
Note
This is a frontend learning project. The displayed jobs and pay rates are sample data, not verified live openings. External logo URLs may become unavailable; local images can be used as an alternative.
