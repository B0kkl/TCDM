# TCDM

The Traffic Crime Data Management System (TCDM) is a PHP web application for managing traffic offence records, receipts and officer duty rosters. Its dashboard brings together record management and reporting in one interface.

## Features

- Record and manage traffic offences.
- Create and manage receipt records.
- Maintain officer duty rosters.
- View dashboard totals and reports, including accident-type distribution.
- Register officers and access the application through a login page.
- Generate PDF documents using the bundled TCPDF library.

## Requirements

- A PHP-enabled web server, such as Apache through XAMPP
- PHP with the MySQLi extension
- MySQL or MariaDB
- A modern web browser

## Local setup

1. Clone the repository into your web server's document directory.

   ```sh
   git clone https://github.com/B0kkl/TCDM.git
   ```

2. Start Apache and MySQL/MariaDB.
3. Create the `traffic_crime_db` database. The repository does not include a database export or installation script. Obtain the matching schema from the project maintainer before attempting to use the application.
4. Update the database connection values in the PHP files to match your local database environment. The current code uses a local MySQL connection.
5. Review the TCPDF includes. Some files use an absolute XAMPP path, which must match your installation.
6. Open `http://localhost/TCDM/login.php` in your browser. Once signed in, use the dashboard to navigate the available modules.

## Project structure

| File or directory | Purpose |
| --- | --- |
| `index.php` | Main dashboard and navigation |
| `login.php`, `register.php`, `server.php` | Account forms and server-side processing |
| `TCDMOffence.php` | Offence records |
| `TCDMReceipt.php` | Receipt records |
| `TCDMDutyRooster.php` | Duty roster |
| `TCDMReport.php` | Reports and charts |
| `generate_pdf.php`, `generat_pdf.php` | PDF generation |
| `tcpdf/` | Bundled TCPDF library |
| `tot/` | Additional copies of selected application files |

## Deployment notes

The application requires a PHP server and a database. The included GitHub Pages workflow publishes static content and does not run PHP or provide a database.

Use a local development environment while completing installation. Before handling real records or deploying publicly, have the application reviewed for production readiness and appropriate data protection.

## Contributing

Open an issue to describe a problem or propose a change. For code contributions, submit a pull request with a clear description of the change and how you verified it.
