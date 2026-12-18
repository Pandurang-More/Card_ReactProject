# React Job Cards

A simple and responsive job listing application built using React.js, JavaScript, and CSS Flexbox. It displays job openings dynamically using reusable components, props, and the map() method.

## Features

- Responsive job card layout
- Reusable React components
- Dynamic rendering of 10 job cards
- Company logos and job details
- Employment type and experience level
- Salary and location information
- Save and Apply Now button UI
- Modern dark-themed interface

## Technologies Used

- React.js
- JavaScript (ES6+)
- HTML / JSX
- CSS3
- Vite
- Lucide React

## Project Structure

```text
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
```

## Installation and Setup

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the localhost URL displayed in the terminal.

## How It Works

1. Job details are stored in an array of objects.
2. The map() method dynamically generates job cards.
3. Props transfer data from App.jsx to the Card component.
4. CSS Flexbox arranges the cards into a responsive layout.

## Concepts Learned

- React Functional Components
- Props and Data Passing
- Component Reusability
- Arrays and Objects
- JavaScript map() Method
- Dynamic Rendering
- JSX
- CSS Flexbox
- Responsive Web Design

## Future Enhancements

- Job search and filtering
- Functional Save and Apply Now buttons
- Save jobs using Local Storage
- REST API integration

## Note

This project is developed for learning and practicing React.js fundamentals. The job listings are sample data.
