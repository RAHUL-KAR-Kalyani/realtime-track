# Realtime Device Track

A simple web application to track devices' real-time locations using [Leaflet](https://leafletjs.com/) for maps and [Socket.IO](https://socket.io/) for real-time communication.

## Features

- Real-time location sharing and tracking on a map
- Multiple users can see each other's locations live
- Map powered by OpenStreetMap and Leaflet

## Project Structure

```
app.js
package.json
public/
  css/
    style.css
  js/
    script.js
views/
  index.ejs
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)
- [npm](https://www.npmjs.com/)

### Installation

1. Clone the repository:
    ```sh
    git clone <repository-url>
    cd Realtime-device-track
    ```

2. Install dependencies:
    ```sh
    npm install
    ```

### Running the Application

Start the server:
```sh
npm start
```
or for development with auto-reload:
```sh
npm run dev
```

The app will be available at [http://localhost:8080](http://localhost:8080).

## Usage

- Open the app in your browser.
- Allow location access when prompted.
- Your location will be shared and displayed on the map.
- Open the app in another browser/device to see real-time tracking.

## Technologies Used

- [Express](https://expressjs.com/)
- [EJS](https://ejs.co/)
- [Socket.IO](https://socket.io/)
- [Leaflet](https://leafletjs.com/)
- [OpenStreetMap](https://www.openstreetmap.org/)

## License

This project is licensed under the