# Sign In / Sign Up Page

A modern, responsive authentication interface built with **Node.js** and **Express**. This project features a seamless transition between Sign In and Sign Up panels, robust form validation, and enhanced user experience features.

## 🚀 Features

- **Dual-Panel Design**: Smooth sliding animation between Login and Registration forms.
- **Form Validation**:
  - **Client-Side**: Native browser tooltips for immediate feedback.
  - **Server-Side**: Backend checks to ensure data integrity.
  - **Password Strength**: Enforces 8+ characters, uppercase, lowercase, number, and special character.
- **Enhanced UX**:
  - **Enter Key Navigation**: Smart cursor movement to the next field on Enter key press.
  - **Password Toggle**: Show/Hide password functionality.
  - **Mobile Responsive**: Adaptive design for smaller screens.
- **Tech Stack**:
  - **Frontend**: HTML5, CSS3, JavaScript (Fetch API)
  - **Backend**: Node.js, Express.js

## 🛠️ Installation

1.  **Clone the repository** (if applicable) or download the source code.
2.  **Navigate to the project directory**:
    ```bash
    cd "d:\dsa ariv\project\signin page"
    ```
3.  **Install dependencies**:
    ```bash
    npm install
    ```

## 🏃‍♂️ Usage

1.  **Start the server**:
    ```bash
    node server.js
    ```
2.  **Open your browser** and visit:
    ```
    http://localhost:3000
    ```

## 📂 Project Structure

- `public/`: Contains static assets.
  - `index.html`: The main HTML structure.
  - `style.css`: Styling and animations.
- `server.js`: Node.js Express server handling routes and API logic.

## 🔒 API Endpoints

- **POST** `/login`: Authenticate existing user.
- **POST** `/register`: Register new user with validation.
