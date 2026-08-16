# 🏥 Hospital Management & Healthcare Analytics

An end-to-end **Hospital Management and Healthcare Analytics** project combining **Power BI, MySQL, Python, Flask, Excel datasets, and SQL** to organize hospital data and generate meaningful operational insights.

The project includes patient, doctor, appointment, department, staff, rooms, beds, surgery, medical tests, medicines, suppliers, hospital bills, and satisfaction data.

## 📊 Project Overview

Healthcare organizations generate large amounts of operational data every day. This project demonstrates how raw hospital data can be collected, stored, processed, and transformed into an interactive analytics solution.

### Key Technologies

* **Power BI** — Interactive healthcare dashboard and data visualization
* **MySQL** — Relational database management
* **Python** — Data processing and backend development
* **Flask** — Web application for database connection and file uploads
* **Pandas** — Excel/CSV data processing
* **NumPy** — Data transformation
* **SQL** — Database structure and data management
* **Excel** — Source datasets

## 🚀 Project Features

### 📈 Healthcare Analytics Dashboard

The Power BI dashboard provides a centralized view of hospital operations and healthcare data.

It can be used to analyze areas such as:

* Patient information
* Doctor and staff data
* Appointments
* Hospital departments
* Room and bed availability
* Surgeries
* Medical tests
* Medicines
* Hospital billing
* Supplier information
* Patient satisfaction

### 🗄️ MySQL Database Integration

The project includes a Flask-based application that allows users to connect to a MySQL database using:

* Host
* Username
* Password
* Database name

The application validates the database connection before allowing users to upload data.

### 📂 Multiple File Upload

The application supports uploading multiple:

* `.csv`
* `.xlsx`
* `.xls`

files.

Each uploaded file can be converted into a database table using the filename as the table name. The existing uploader implementation uses Pandas to read Excel/CSV data and MySQL Connector to create tables and insert records.

### 🔄 Data Pipeline

```text
Excel / CSV Files
       ↓
   Flask Upload
       ↓
 Python + Pandas
       ↓
 Data Processing
       ↓
     MySQL
       ↓
    Power BI
       ↓
Healthcare Analytics Dashboard
```

## 📁 Dataset Structure

The project contains datasets covering different hospital operations:

| Dataset                 | Purpose                      |
| ----------------------- | ---------------------------- |
| Doctor.xlsx             | Doctor information           |
| patient.xlsx            | Patient information          |
| Appointment.xlsx        | Appointment records          |
| Department.xlsx         | Hospital departments         |
| Staff.xlsx              | Hospital staff               |
| Rooms.xlsx              | Room information             |
| Beds.xlsx               | Bed information              |
| Surgery.xlsx            | Surgery records              |
| Patient_Tests.xlsx      | Patient test records         |
| Medical Tests.xlsx      | Medical test information     |
| medicine_patient.xlsx   | Medicine/patient records     |
| Medical Stock.xlsx      | Medical inventory            |
| Supplier.xlsx           | Supplier information         |
| Hospital Bills.xlsx     | Hospital billing information |
| Satisfaction Score.xlsx | Patient satisfaction data    |

## 🛠️ Flask Application

The Flask application provides two major workflows:

### 1. Database Connection

Users provide their MySQL connection details through the web interface.

```text
Host
Username
Password
Database
        ↓
Test MySQL Connection
        ↓
Successful → Upload Page
```

### 2. File Upload

After connecting to MySQL, users can select multiple CSV or Excel files.

The application:

1. Validates the file extension.
2. Secures the uploaded filename.
3. Saves the file temporarily.
4. Reads the data using Pandas.
5. Creates a corresponding MySQL table.
6. Inserts the records.
7. Reports the upload result.
8. Removes the temporary uploaded file.

The uploaded HTML interface explicitly supports multiple CSV/Excel files and explains that each filename is used as the table name.

## 🐍 Backend Architecture

The Flask backend uses:

```python
Flask
Pandas
MySQL Connector
NumPy
Werkzeug
```

The application defines a `DatabaseManager` responsible for testing MySQL connections, determining MySQL data types, creating tables, and uploading records.

The backend reads CSV files with Pandas and Excel files with `read_excel()`, then uploads the resulting DataFrame into MySQL.

## 🗃️ Database Workflow

The application dynamically generates a table based on the uploaded DataFrame.

A simplified structure is:

```text
Uploaded File
     │
     ├── File Name → Table Name
     │
     ├── Column Names → Database Columns
     │
     └── Data Types → MySQL Types
```

Each generated table also contains an auto-incrementing ID and upload timestamp according to the current implementation.

## 📊 Power BI

The project includes a Power BI dashboard file:

```text
hospital_dashboard.pbix
```

Power BI can be connected to the prepared hospital database to create interactive reports and analyze hospital performance from multiple perspectives.

### Potential Dashboard Areas

* 👨‍⚕️ Doctor & Staff Analysis
* 🧑‍🤝‍🧑 Patient Analysis
* 📅 Appointment Analysis
* 🏥 Department Analysis
* 🛏️ Room & Bed Utilization
* 🔬 Medical Test Analysis
* 💊 Medicine & Medical Stock
* 🩺 Surgery Analysis
* 💰 Hospital Billing
* ⭐ Patient Satisfaction
* 🚚 Supplier & Inventory Analysis

## 📂 Recommended Repository Structure

```text
hospital-management-analytics/
│
├── app.py
├── hospital_data.sql
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── index.html
│   └── upload.html
│
├── powerbi/
│   └── hospital_dashboard.pbix
│
├── data/
│   ├── Doctor.xlsx
│   ├── patient.xlsx
│   ├── Appointment.xlsx
│   ├── Department.xlsx
│   ├── Staff.xlsx
│   ├── Rooms.xlsx
│   ├── Beds.xlsx
│   ├── Surgery.xlsx
│   ├── Patient_Tests.xlsx
│   ├── Medical Tests.xlsx
│   ├── medicine_patient.xlsx
│   ├── Medical Stock.xlsx
│   ├── Supplier.xlsx
│   ├── Hospital Bills.xlsx
│   └── Satisfaction Score.xlsx
│
└── screenshots/
    └── dashboard.png
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/hospital-management-analytics.git
cd hospital-management-analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install flask pandas mysql-connector-python numpy werkzeug openpyxl
```

Or, if a `requirements.txt` file is provided:

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL

Create a MySQL database and ensure the database user has the required permissions.

The application's connection page accepts the MySQL host, username, password, and database name.

### 5. Run the Flask Application

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

## 🔐 Security Notes

Before deploying this project publicly:

* Never commit real database passwords.
* Never commit production credentials.
* Replace the development Flask secret key.
* Use environment variables for database configuration.
* Disable Flask debug mode in production.
* Add sensitive files to `.gitignore`.
* Restrict database permissions to only what the application requires.

The current application contains a placeholder Flask secret key and runs with debug mode enabled, so these settings should be changed before production deployment.

## 🎯 Project Objectives

This project demonstrates practical skills in:

* Healthcare data analytics
* Business intelligence
* Power BI dashboard development
* SQL database management
* Python data processing
* Flask web development
* ETL/data ingestion
* Excel data handling
* Relational data modeling
* Data visualization
* Healthcare operational analysis

## 💡 Why This Project?

This project brings together multiple technologies into a single healthcare analytics workflow.

Instead of treating Excel files, databases, backend applications, and dashboards as separate components, the project demonstrates how they can work together:

**Data → Processing → Database → BI → Insights**

This makes the project suitable as a portfolio demonstration for roles involving:

* Data Analyst
* Business Intelligence Analyst
* Power BI Developer
* SQL Developer
* Python Developer
* Healthcare Data Analyst

## 🔮 Future Improvements

Potential enhancements include:

* Add authentication and user roles
* Use environment variables for configuration
* Improve database schema and relationships
* Add automated ETL pipelines
* Add data validation and duplicate detection
* Add API endpoints
* Add dashboard screenshots
* Add automated data refresh
* Add logging and error monitoring
* Add Docker support
* Add unit and integration tests
* Deploy the Flask application
* Connect Power BI directly to the production database

## 👨‍💻 Author

**Ananya Paiya**

If you found this project useful, consider giving the repository a ⭐.

---

### 🏷️ Suggested GitHub Topics

```text
power-bi
healthcare-analytics
hospital-management
data-analytics
business-intelligence
python
flask
mysql
sql
pandas
data-visualization
healthcare
etl
dashboard
excel
```

### 📌 Suggested Repository Description

> End-to-end Hospital Management & Healthcare Analytics project using Power BI, MySQL, Python, Flask, SQL, and Excel datasets to transform hospital data into actionable insights.
