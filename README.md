# Recipe Gallery (React)

A simple interactive React application showcasing a recipe gallery. Users can browse through recipe images with "Next" and "Previous" buttons. This project demonstrates React state management and dynamic UI updates.

## Features

- Displays a gallery of recipe images with descriptions
- Navigate through images using **Next** and **Previous** buttons
- Prevents navigation beyond the first or last image
- Built with React functional components and hooks
- Includes unit tests for normal and edge cases

## Demo

> Images are loaded from direct browser URLs


## Installation

1. Clone the repository
```bash
git clone < url-repo >
cd recipe-gallery

2. Install dependencies
    npm install

3. Start the development server
    npm start

The app will run at http://localhost:3000.

Run unit tests using:
    npm test
```

* This project includes tests for:

    Rendering images and descriptions correctly

    Navigating with Next/Previous buttons

    Edge cases like first/last image button disabling

* Technologies Used

    React

    React Hooks (useState)

    React Testing Library & Jest

    JavaScript (ES6+)

* Notes

    The images are referenced via direct URLs, so make sure the links remain active.

    You can replace any image URL in imageList.js with your preferred recipe image.