# React Prop Drilling Project

A React job-listing interface built to demonstrate prop drilling in React. Job information is stored in `App.jsx`, passed to reusable `Card` components, and rendered as a grid of job cards.

## Features

- Displays job listings for companies such as Google, Microsoft, Amazon, and others
- Shows company name and logo, posting date, role, job type, experience level, hourly rate, and location
- Uses Lucide React icons for the bookmark button
- Demonstrates passing data from a parent component to child components with props
- Uses a flexible wrap layout for the job-card grid

## Tech Stack

- React 19
- Vite 8
- JavaScript (ES modules)
- CSS
- Lucide React
- Oxlint

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm

### Installation

```bash
npm install
```

### Run the Development Server

```bash
npm run dev
```

Open the local URL shown by Vite in your browser.

### Build for Production

```bash
npm run build
```

### Preview the Production Build

```bash
npm run preview
```

### Run the Linter

```bash
npm run lint
```

## Project Structure

```text
react_application/
├── public/
├── src/
│   ├── assets/
│   ├── component/
│   │   ├── card.jsx
│   │   └── Navbar.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
└── package.json
```

## How Prop Drilling Works

1. `App.jsx` defines the `jobData` array.
2. `App` maps over the array and passes each listing field to `Card` as props.
3. `card.jsx` receives those props and renders the company, role, schedule, experience, rate, and location.

Example:

```jsx
<Card
  companyName={elem.companyName}
  jobRole={elem.jobRole}
  location={elem.location}
/>
```
