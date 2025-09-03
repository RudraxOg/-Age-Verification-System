# Age Verification System

A modern, responsive web-based age verification system that validates user access based on their age input, featuring an attractive user interface with visual feedback.

## Features

- Clean, modern user interface
- Responsive design that works on all devices
- Smooth animations and transitions
- Visual feedback with color-coded messages
- Age input validation with error handling
- Different messages based on age categories:
  - Invalid input handling
  - Under 18 restrictions
  - Adult verification (18+)
  - Century-old recognition (100+)
  - Newborn detection (age 0)

## How to Use

1. Open `index.html` in a web browser
2. Enter your age in the input field
3. Click the "Verify Age" button
4. View the color-coded verification result message
   - Green background: Access granted
   - Red background: Access denied or error

## Age Categories and Messages

- Invalid Input: "Please enter a valid number!"
- Negative Age: "Invalid age, So you can't access the site!"
- Age 0: "You are just born, So you can't access the site!"
- Under 18: "You must be 18+, So you can't access the site!"
- 18 and Above: "You are an adult, So you can access the site!"
- 100 and Above: "You are a century old, So you can access the site!"

## Technical Details

- Built with pure HTML and JavaScript
- No external dependencies required
- Client-side validation
- Responsive design

## File Structure

```
├── index.html    # Main HTML file with age verification form
└── README.md     # Project documentation
```

## Development

To modify the age verification logic, edit the JavaScript code in the `index.html` file. The main logic is handled by an event listener on the submit button that processes the user's input and displays appropriate messages.
