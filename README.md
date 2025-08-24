# ShopBot: E-commerce Product Management Automator

![Project Status](https://img.shields.io/badge/status-Phase%201%20Complete-green)
![Python Version](https://img.shields.io/badge/python-3.9+-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

ShopBot is a powerful Python application designed to automate the management of e-commerce products. It reads product information from a local Excel file, syncs it with a database, and uses a web bot to upload the data and associated images to your online store, saving you hours of manual work.

This tool is built to be easily configured and extended, with a clear separation between data management, web automation, and configuration.

---

### Key Features

- **Excel-to-Database Sync**: Reads data from a `.xlsx` file and imports it into a structured SQLite database.
- **Automatic File Discovery**: Scans local folders to find product images and description files, linking them to the correct products.
- **Web Automation**: Uses Playwright to automatically log in to an e-commerce admin panel and upload product data, images, and descriptions.
- **Configurable**: All key settings (URLs, file paths, browser settings) are managed in a simple `config.json` file.
- **Hungarian Language Support**: Natively handles mapping from Hungarian spreadsheet columns to the English database schema.
- **Modular Architecture**: Cleanly separated modules for data handling (`data_manager.py`) and web automation (`bot_driver.py`).

---

### How It Works

The workflow is designed to be simple and efficient:

1.  **Prepare Data**: You fill out a `products.xlsx` file with your product details. For each product, you create a folder named after its SKU and place images and a description file inside.
2.  **Import Data**: Run a script to import the Excel data into the local `products.db` database.
3.  **Scan Files**: Run another script to scan your product folders, linking images and descriptions to the database records.
4.  **Automate Upload**: The main application (in a future phase) will use the Bot Driver to upload all "ready" products to your e-commerce site.

---

### Project Status

- **Phase 1: Backend & Automation Core (Complete)**
  - [x] Database schema and setup script.
  - [x] Data manager for all file and database operations.
  - [x] Web bot driver with login and upload capabilities.
  - [x] Comprehensive command-line setup and testing scripts.

- **Phase 2: Graphical User Interface (GUI) (Not Started)**
  - [ ] Develop a PyQt-based GUI for easier management.
  - [ ] Implement a control panel to trigger actions (import, scan, upload).
  - [ ] Create a database viewer to see product status.

---

### Tech Stack

- **Backend**: Python 3
- **Data Processing**: Pandas, OpenPyXL
- **Database**: SQLite3
- **Web Automation**: Playwright
- **GUI (Planned)**: PyQt5 / PyQt6

---

### Folder Structure

```
shopbot/
├── data/
│   ├── products.xlsx             # Your main product data file
│   └── products/                 # Root folder for product assets
│       └── SKU001/               # Folder for one product, named by its SKU
│           ├── image1.jpg
│           └── description.txt
├── chrome_profile/               # Stores browser session data for persistent login
├── main.py                       # Main application entry point (currently a system checker)
├── bot_driver.py                 # Handles all web automation tasks
├── data_manager.py               # Handles all database and file operations
├── database_setup.py             # Script to initialize the database
├── simple_import.py              # A simple script to import data from Excel
├── create_sample_data.py         # Script to generate sample data for testing
├── config.json                   # All application settings
├── products.db                   # The SQLite database file
└── README.md                     # This file
```

---

### Setup and Installation

Follow these steps to get ShopBot running on your local machine.

#### 1. Prerequisites

- Python 3.9 or newer
- `pip` (Python package installer)

#### 2. Clone the Repository

```bash
git clone <repository-url>
cd shopbot
```

#### 3. Install Dependencies

Install the required Python libraries using the `requirements.txt` file.

```bash
pip install -r requirements.txt
```

#### 4. Install Browser Binaries

ShopBot uses Playwright for web automation, which requires browser binaries to be installed.

```bash
playwright install chromium
```

#### 5. Create the Database

Run the setup script to create the `products.db` file with the correct table structure.

```bash
python database_setup.py
```

#### 6. Generate Sample Data (Optional but Recommended)

To test the system, you can generate a complete set of sample data, including an Excel file, product folders, images, and descriptions.

```bash
python create_sample_data.py
```

---

### Configuration

Before running the application, you must edit the **`config.json`** file to match your environment and target e-commerce site.

```json
{
  "database": {
    "path": "products.db"
  },
  "files": {
    "product_data_xlsx": "data/products.xlsx",
    "products_root_folder": "data/products"
  },
  "browser": {
    "profile_path": "chrome_profile",
    "headless": false
  },
  "ecommerce": {
    "site_url": "https://your-shop.com",
    "login_url": "https://your-shop.com/admin/login",
    "upload_url": "https://your-shop.com/admin/products/upload"
  }
}
```

- **`headless`**: Set to `true` to run the browser invisibly in the background, or `false` to watch it work.
- **`ecommerce`**: **You must update these URLs** to point to your website's admin panel.

---

### Usage Guide

#### 1. Prepare Your Product Data

- **Excel File**: Open `data/products.xlsx` and fill in your product details. The required Hungarian columns are:
  - `Kategória`, `Kategória 2`, `Kategória 3`
  - `Termék kód`, `Terméknév`
  - `Méret (cm)`, `Részek száma`
  - `Szín`, `Anyag`, `Vastagság`, `Ár`
- **Product Folders**: For each product, create a folder inside `data/products/`. The folder name must be the product's **SKU** (e.g., `data/products/SKU001/`).
- **Images & Descriptions**: Place all images and a `description.txt` file for a product inside its corresponding SKU folder.

#### 2. Import Data to Database

Use this command to convert the Excel data and sync it to the database. This command is safe to run multiple times.

```bash
python -c "from data_manager import DataManager; dm = DataManager(); dm.convert_xlsx_to_csv('data/products.xlsx', 'data/products_sanitized.csv'); dm.sync_csv_to_db('data/products_sanitized.csv'); dm.close()"
```

#### 3. Scan for Local Files

Run this command to make the application aware of the images and description files you added.

```bash
python -c "from data_manager import DataManager; dm = DataManager(); dm.scan_and_sync_filesystem('data/products'); dm.close()"
```

#### 4. Run the System Checker

To verify that everything is set up correctly, run the main script.

```bash
python main.py
```

This will check for missing files, validate the database, and confirm that all modules are ready.

---

### Roadmap

- [ ] **Phase 2: GUI Development**: Build a user-friendly interface with PyQt.
- [ ] **Phase 3: Full Integration**:
  - [ ] Create a "one-click" workflow to run all steps.
  - [ ] Add better error handling and reporting in the UI.
  - [ ] Implement multi-threading to keep the UI responsive during long tasks.

---

### Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue to discuss your ideas.

---

### License

This project is licensed under the MIT License. See the `LICENSE` file for details.
