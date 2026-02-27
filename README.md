# 📍 Place Picker Project

A full-stack web application that allows users to browse and select places from a curated list, manage their favorite places, and view details. Built with React for the frontend and Express.js for the backend, this project demonstrates modern web development practices including data fetching, state management, and responsive UI design.

## 🚀 Features

- 📍 **Interactive Place Selection**: Browse and select from a list of available places
- 🧠 **User-Friendly UI**: Clean, intuitive interface with modal dialogs and progress indicators
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- ⚡ **Fast Performance**: Built with Vite for rapid development and optimized builds
- 🔄 **Modular Architecture**: Reusable React components and organized code structure
- 🌐 **Full-Stack Integration**: RESTful API backend for data management
- 🗑️ **Delete Confirmation**: Safe removal of selected places with confirmation dialogs

## 🧱 Tech Stack

### Frontend
- **React 19** - Modern UI library with hooks and functional components
- **Vite** - Fast build tool and development server
- **CSS3** - Custom styling with responsive design
- **ESLint** - Code linting and quality assurance

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework for API development
- **Body Parser** - Middleware for parsing request bodies
- **File System** - JSON file-based data storage

## 📁 Project Structure

```
Place-Picker-Project/
├── public/                    # Static assets
├── src/                       # Frontend source code
│   ├── components/            # Reusable React components
│   │   ├── AvailablePlaces.jsx
│   │   ├── DeleteConfirmation.jsx
│   │   ├── Error.jsx
│   │   ├── Modal.jsx
│   │   ├── Places.jsx
│   │   └── ProgressBar.jsx
│   ├── App.jsx                # Main application component
│   ├── http.js                # HTTP utility functions
│   ├── loc.js                 # Location-related utilities
│   ├── index.css              # Global styles
│   └── main.jsx               # Application entry point
├── backend/                   # Backend API server
│   ├── app.js                 # Express server setup
│   ├── data/                  # JSON data files
│   │   ├── places.json
│   │   └── user-places.json
│   ├── images/                # Static image assets
│   └── package.json
├── index.html                 # Main HTML file
├── package.json               # Frontend dependencies
├── vite.config.js             # Vite configuration
└── README.md                  # Project documentation
```

## 🛠 Installation & Setup

### Prerequisites

Make sure you have Node.js (version 16 or higher) and npm installed:

```bash
node --version
npm --version
```

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/ankurtyagi-dev/Place-Picker-Project.git
   cd Place-Picker-Project
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   cd ..
   ```

4. **Start the backend server**
   ```bash
   cd backend
   node app.js
   ```
   The backend will run on `http://localhost:3000` (or check the console output).

5. **Start the frontend development server** (in a new terminal)
   ```bash
   npm run dev
   ```
   The frontend will be available at `http://localhost:5173`.

## 🧠 How to Use

1. Open your browser and navigate to `http://localhost:5173`
2. Browse the list of available places
3. Click on a place to view its details
4. Add places to your favorites by selecting them
5. Manage your selected places - view details or remove them with confirmation
6. The app will fetch data from the backend API and update your selections

## 📈 Ideas for Expansion

You could enhance this project by adding:

- 🗺️ **Map Integration**: Integrate Google Maps or Mapbox for visual location display
- 🔍 **Search & Filter**: Add search functionality and category filters for places
- 🌐 **External APIs**: Connect to real-world place APIs (Google Places, Foursquare)
- 📍 **Geolocation**: Use browser geolocation for nearby places
- 🎨 **Enhanced UI**: Add animations, themes, and improved visual design
- 🔐 **Authentication**: User accounts and personalized place collections
- 💾 **Database**: Replace JSON files with a proper database (MongoDB, PostgreSQL)
- 🧪 **Testing**: Add unit and integration tests with Jest and React Testing Library

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

Please ensure your code follows the existing style and includes appropriate tests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

If you have any questions or suggestions, feel free to open an issue or contact the maintainers.