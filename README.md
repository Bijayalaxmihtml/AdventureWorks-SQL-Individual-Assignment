# AdventureWorks-SQL-Individual-Assignment
SQL sales analysis using AdventureWorks2025, SQL Server, Python and Jupyter Notebook.
# AdventureWorks sales analysis

This project analyses sales in the AdventureWorks database using SQL, Python and a Jupyter Notebook.

**Open this notebook:** `AdventureWorks_Sales_Analysis.ipynb`

It holds the code, the results, the charts and my explanations.

## Requirements
- SQL Server 2025 with the backup `AdventureWorks2025.bak` restored as a database called `AdventureWorks2025`. The server must be running.
- Microsoft **ODBC Driver 18 for SQL Server**
- Python 3 with Jupyter

Install the Python packages with:

    pip install pyodbc pandas matplotlib notebook

## Set up the connection
Open the notebook and edit the settings at the top of the first code cell (the one under "0. Connection"):

| Setting | What to write |
|---|---|
| `server` | The server name, without the port. For example `localhost` |
| `port` | For example `1433` for Docker. Leave it empty if you do not use a port |
| `login_method` | `"windows"` or `"sql"`. Docker normally uses `"sql"` |
| `sql_username` | Your username, only if you use `"sql"` (for example `sa`) |
| `trust_local_certificate` | Set to `True` only for your own local server with a self-signed certificate. Otherwise keep `False` |

If you use SQL login, a box appears when you run the cell and you type the password there. The password is not saved in the notebook. Never write it in the code or upload it to the repository.

If the connection fails, you get an error code (SQLSTATE) and no other details. A common reason is that the server is not running or the port is wrong.

## How to run it
1. Choose **Restart Kernel and Run All**.
2. Enter your password when asked.
3. Save the notebook, so that the tables and charts are stored in the file.

The last cell closes the database connection.

## Project contents

## The project includes:

1. Sales by product category.

2. Monthly sales analysis.

3. Sales by region and unique customers.

4. SQL queries and Python code.

5. Result tables and charts.

6. Validation checks to compare sales totals.

7. A reusable Python function for comparing sales periods.

