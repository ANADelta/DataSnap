# 📊 DataSnap - Modern File Analyzer

A sleek, browser-based file analysis and cleaning app built with **Flask**, **Pandas**, and a dynamic **Tailwind CSS** frontend.

Upload a CSV, TXT, or Excel file and get instant insights. The app automatically detects and formats common data types, provides rich metadata, and allows you to apply interactive cleaning filters with a live preview—all without leaving your browser.

 <!-- It's highly recommended to add a screenshot of the app here! -->

---

## 🚀 Features

-   **Multi-Format Upload**: Supports CSV, TXT, XLSX, and XLS files.
-   **Group Management**: Work with multiple datasets in a single session, organized into groups.
-   **Automated Cleaning**:
    -   Intelligently parses and splits name columns (e.g., `Last, First M.` → `First`, `Middle`, `Last`).
    -   Standardizes phone numbers into a clean `(XXX) XXX-XXXX` format.
    -   Converts date-like columns into a consistent `YYYY-MM-DD` format.
-   **Interactive Filtering**:
    -   Apply cleaning rules like **"Remove Duplicates"** or **"Remove Rows with Junk Values"**.
    -   Build a stack of multiple filters and see the results instantly.
    -   Your filter workflow is saved per-group in your session.
-   **Rich Data Visualization**:
    -   Key statistics dashboard (rows, columns, missing values, duplicates).
    -   Doughnut charts for a quick overview of data quality.
    -   Live data preview table that updates as you apply filters.
-   **Modern UI**:
    -   A beautiful, responsive interface built with **Tailwind CSS**.
    -   Light and Dark mode support.
    -   Interactive sidebars and toast notifications for a smooth user experience.
-   **Export Cleaned Data**: Download your processed data as a CSV or XLSX file.

---

## 🛠️ Technologies Used

-   **Backend**: Python 3, Flask, Pandas
-   **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript, Chart.js, Tabulator (interactive grid)
-   **Core Libraries**: `chardet` (encoding detection), `openpyxl` (Excel), `xlsxwriter` (Excel export)

---

## 🧪 How to Run Locally

Follow these steps to get the application running on your local machine.

#### 1. **Prerequisites**

-   Python 3.10–3.12 (Recommended: 3.11 for prebuilt wheels of `pandas`)
-   `pip` (Python package installer)

#### 2. **Clone the Repository**

```bash
git clone https://github.com/OBrian-bit/DataSnap.git
cd DataSnap
```

#### 3. **Set Up a Virtual Environment (Recommended)**

A virtual environment keeps your project's dependencies isolated.

-   **On macOS/Linux:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
-   **On Windows:**
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

#### 4. **Install Dependencies**

Install all the required Python libraries.

```bash
pip install -r requirements.txt
```

If you are on Python 3.13 and encounter build errors for `pandas`, please use Python 3.11.

#### 5. **Run the Application**

```bash
python app.py
```

The terminal will show output indicating that the server is running, usually with a message like:
`* Running on http://127.0.0.1:5000`

#### 6. **Open in Your Browser**

Open your web browser and navigate to the local address:

**[http://127.0.0.1:5000](http://127.0.0.1:5000)**

You should now see the DataSnap application interface, ready for you to upload a file!

---

## 📁 File Structure

```
.
├── app.py             # Main Flask backend logic and API routes
├── templates/
│   └── index.html     # The complete user interface (HTML, CSS, JS)
├── uploads/           # Temporary folder for uploaded files (auto-created)
├── requirements.txt   # Python dependencies
└── README.md          # You are here!
```

---

## 🧼 Data Cleaning & Processing Logic

-   **Initial Processing**: On upload, the app automatically detects file encoding and applies standard formatting for names, phones, and dates.
-   **Interactive Filtering**: The `/apply-filters` API endpoint receives filter rules from the frontend, re-processes the original dataset with these new rules, and returns updated statistics and a data preview.
-   **Filter Types**:
    -   `remove_duplicates`: Remove exact duplicate rows across all columns.
    -   `remove_duplicates_subset`: Remove duplicates considering only a subset of columns.
    -   `remove_junk`: Remove rows containing selected junk values (per-column or across all columns).
    -   `fuzzy_dedupe`: Remove near-duplicate rows using string similarity (difflib) on a chosen column with a configurable threshold.
-   **Async Processing**: For large datasets, use the async flow:
    -   `POST /start-job/<group_id>`: Starts a background cleaning job with current filters.
    -   `GET /job-status/<job_id>`: Polls job progress and returns the final cleaned preview and stats when complete.
-   **Removed Rows Review**: The server also returns a small preview of removed rows in the latest action to aid auditability.
-   **State Management**: All uploaded files and their applied filters are stored in the user's server-side session, allowing for a persistent workflow.
-   **Export**: The export functionality re-runs the entire cleaning pipeline (initial formatting + user filters) on the original file to ensure the final output is fully processed.

---

## ✨ UX Enhancements

-   **Interactive Data Grid**: Preview is now powered by Tabulator (sortable, filterable, paginated, and movable columns).
-   **Presets**: Quickly apply common cleaning presets from a dropdown.
-   **Chart Interactions**: Click the "Duplicate" slice in the Row Quality chart to add a duplicate-removal filter.
-   **Async Progress**: A progress bar and status text show real-time updates during background cleaning.
-   **Removed Rows Tab**: See a preview of removed rows for transparency and verification.

---

## 🔒 Security Note

This project is configured for local development and demonstration. For a production environment, please consider the following:

-   **Secret Key**: Replace the hardcoded `app.config['SECRET_KEY']` in `app.py` with a secure, environment-loaded variable.
-   **File Sanitization**: Implement stricter checks on uploaded file contents and metadata.
-   **Deployment**: Use a production-grade WSGI server (like Gunicorn or Waitress) instead of Flask's built-in development server.
-   **HTTPS**: Configure your deployment to use HTTPS to encrypt traffic.
```

