# AeroQueue

AeroQueue is a responsive, browser-based smart boarding dashboard for airport
operations. It provides a live flight overview, domestic and international
tabs, passenger boarding controls, assistance handling, and a public LED-style
display.

## Features

- Domestic and international flight views
- Flight search and sorting by time, gate, status, or destination
- Detailed flight, aircraft, occupancy, and passenger information
- Automated and manually controlled boarding workflows
- Pause, skip, end, and assistance actions
- Priority passenger highlighting and seat visualization
- Public LED display mode for airport screens
- Live Hyderabad clock and light/dark themes
- Responsive layout for desktop and mobile displays

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript (ES6)
- Remix Icon
- Google Fonts (Inter)

No build tools or package installation are required.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/yashwanthk87/AERO_QUEUE.git
   cd AERO_QUEUE
   ```

2. Open `index.html` directly in a browser, or serve the project locally:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

An internet connection is needed for the Inter font and Remix Icon CDN assets.

## Project Structure

```text
.
├── index.html   # Main application interface
├── app.js       # Application logic and UI behavior
├── flights.js   # Flight and passenger data
├── styles.css   # Layout, components, and themes
└── README.md
```

## Customization

- Add or update flight records in `flights.js`.
- Change the visual design and responsive behavior in `styles.css`.
- Modify boarding, filtering, search, and theme behavior in `app.js`.
- Update the airport name and location in `index.html`.

## License

No license has been specified for this project.
