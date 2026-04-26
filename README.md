# NextGenX Timetable Generator

A modern, web-based timetable generator application built with HTML, CSS, JavaScript, and JSP. It features user authentication, automated timetable creation with no faculty clashes, and a responsive design with animations.

## Features

- **User Authentication**: Login and registration system with local storage and database integration.
- **Timetable Generation**: Advanced diagonal algorithm to generate timetables without faculty conflicts.
- **Responsive Design**: Mobile-friendly interface using modern CSS and animations.
- **PDF Export**: Download generated timetables as PDF.
- **Multiple Timetables**: Generate additional timetables while maintaining global faculty availability.

## Project Structure

### HTML Files
- `finalhome.html` - Main homepage with hero section, about, benefits, and footer.
- `login.html` - User login page with form validation and animations.
- `register.html` - User registration page with form inputs.
- `prototype1.html` - Core timetable generator with input forms and table display.
- `trail.html` - Development trail/version of homepage.
- `trail1.html` - Enhanced trail with additional sections.
- `tt.html`, `tt1.html`, `tt2.html`, `tt3.html` - Test/trial timetable pages.

### Backend Files
- `register.jsp` - Server-side registration handler using MySQL database.

### Data Files
- `timetable (1).json` - Sample timetable configuration data.

### Other Files
- `reg.html` - Alternative registration page.

## Prerequisites

- Web server (e.g., Apache Tomcat) for JSP files
- MySQL database for user registration
- Modern web browser with JavaScript enabled

## Database Setup

1. Create a MySQL database named `timetable`
2. Create a `user` table with columns: `username`, `email`, `password`
3. Update database credentials in `register.jsp` (currently set to localhost, root, Sru@2004)

## Installation & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/nextgenx-timetable.git
   cd nextgenx-timetable
   ```

2. Set up the database as described above.

3. Deploy JSP files to a web server (e.g., Tomcat).

4. Open `finalhome.html` in your browser to start.

5. Register a new account via `register.html`.

6. Login via `login.html`.

7. Use `prototype1.html` to generate timetables.

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript
- **Animations**: AOS (Animate On Scroll), Lottie Web
- **Backend**: JSP, MySQL
- **Fonts**: Google Fonts (Poppins)
- **PDF Generation**: jsPDF, html2canvas

## File Descriptions

### Core Application Files
- **finalhome.html**: Landing page showcasing the application features with modern UI.
- **login.html**: Secure login interface with client-side validation.
- **register.html**: User registration form with input validation.
- **prototype1.html**: Main timetable generator with advanced algorithms.

### Development Files
- **trail.html/trail1.html**: Iterative development versions of the homepage.
- **tt.html/tt1.html/tt2.html/tt3.html**: Test versions of timetable interfaces.

### Backend Integration
- **register.jsp**: Handles user registration and database insertion.

### Sample Data
- **timetable (1).json**: Example configuration for timetable generation.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions or support, please open an issue on GitHub.

---

**Note**: This application uses localStorage for client-side data persistence in the demo version. For production, implement proper session management and security measures.