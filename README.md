# Business Analytics System

A web-based Business Analytics System developed using Python, Streamlit, and MySQL. The application helps businesses analyze sales data, generate insights, visualize trends, and export reports through an interactive dashboard.

## Features

- Upload and manage sales datasets (CSV files)
- Store and retrieve data using MySQL
- Interactive dashboard with key business metrics
- Sales trend analysis
- Revenue and performance visualization
- Data filtering and exploration
- PDF report generation
- User-friendly interface built with Streamlit
- Dark and Light theme support

## Technologies Used

### Frontend
- Streamlit
- HTML/CSS

### Backend
- Python

### Database
- MySQL

### Libraries
- Pandas
- NumPy
- Plotly
- Streamlit
- MySQL Connector
- ReportLab (for PDF generation)

## Project Structure

```
Business-Analytics-System/
│
├── app.py
├── analysis.py
├── database.py
├── database.sql
├── file_storage.py
├── pdf_export.py
├── theme.py
├── style.css
├── requirements.txt
│
├── Data.csv
├── Sample_data.csv
├── sales_data_500.csv
├── sales_data_750.csv
├── sales_data_1000.csv
│
└── .gitignore
```

## System Workflow

1. Upload sales data in CSV format.
2. Store data in the MySQL database.
3. Process and analyze business metrics.
4. Display insights through interactive dashboards.
5. Generate downloadable PDF reports.
6. Monitor business performance using visual analytics.

## Installation

### Clone the Repository

```bash
git clone https://github.com/harsh98934/Business-Analytics-System.git
cd Business-Analytics-System
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

Linux/Mac:

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Database Setup

1. Install MySQL.
2. Create a database.
3. Run the SQL script:

```sql
source database.sql;
```

4. Update database credentials inside `database.py`.

## Running the Application

```bash
streamlit run app.py
```

The application will open in your browser automatically.

## Analytics Included

- Total Sales Analysis
- Revenue Analysis
- Product Performance
- Business KPIs
- Dataset Statistics
- Trend Visualization
- Report Generation

## Future Enhancements

- User Authentication
- Predictive Analytics
- Machine Learning Forecasting
- Real-Time Dashboard Updates
- Multi-user Support
- Cloud Deployment

## Author

Harsh Sharma

## License

This project is developed for educational and learning purposes.
