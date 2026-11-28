# Pizza Portal – Desktop Ordering Application

A Python desktop application concept for a small pizza business. The original project description presents a GUI through which customers can register and place pizza orders, with order totals calculated by the application. It also describes an administrative/customer workflow.

## Technologies mentioned in the original project

- **Python**
- **Tkinter** – desktop user interface
- **Pillow** – image handling
- **Requests** and **JSON** – HTTP and data handling
- **smtplib** – email functionality
- **sqlite3 / MySQL** – database technologies mentioned in the original notes
- Python standard-library modules: `math` and `functools`

## Database note

The original README mentions both SQLite and MySQL without clarifying which one is configured in the source. Check the database connection code and configuration before setting up the application; this README intentionally does not assume which backend is authoritative.

## Getting started

1. Install Python 3.
2. Review the source imports and install any third-party packages used by the application, including Pillow and Requests if required.
3. Inspect the database configuration and create the expected schema.
4. Review the email/SMTP configuration before testing registration or email-related features.
5. Locate the application entry point and run it with Python.

The original documentation does not provide a verified entry-point command or database schema.

## Security and maintenance notes

- Do not commit email passwords, API credentials, or database passwords. Use environment variables or a local, untracked configuration file.
- Treat any external payment-page flow as a demonstration unless its integration and security have been independently verified.
- This is a historical project and is not actively maintained.
