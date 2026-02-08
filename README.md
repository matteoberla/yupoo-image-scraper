# Yupoo Image Scraper & SQL Generator

An efficient Python-based tool to scrape images from [Yupoo](https://yupoo.com) albums. It handles the specific Referer requirements for image downloads and can optionally generate SQL insertion statements for database integration.

## 📌 Project Overview

This project was created to automate the tedious process of downloading product images from Yupoo and linking them to a database. 

**Key Objectives:**
- **Automated Download**: Fetch all high-quality images from a given album URL.
- **Header Management**: Automatically handle `Referer` and `User-Agent` headers to bypass Yupoo's hotlinking protection.
- **SQL Generation**: Create a ready-to-run `.sql` file that maps downloaded images to a specific product ID in a relational database (ideal for Supabase/PostgreSQL).
- **Password Support**: Ability to scrape albums protected by a password.

---

## 🚀 Features

- ✅ **Smart Scraping**: Extracts image titles and direct URLs from album pages.
- ✅ **Referer Spoofing**: Each download request includes the specific referer required by Yupoo's servers.
- ✅ **Optional SQL**: Decide whether you just want the images or also the SQL script.
- ✅ **Flexible CLI**: Pass parameters via command line for easy automation.
- ✅ **Auto-Cleanup**: The download directory is cleared and recreated on each run to ensure consistency.

---

## 🛠 Prerequisites

- Python 3.x
- `pip` (Python package manager)

### Dependencies
- `requests`: For handling HTTP requests.
- `beautifulsoup4`: For parsing HTML content.

---

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/yupoo-scrape.git
   cd yupoo-scrape
   ```

2. **Setup Configuration**:
   Create a `config.py` file by copying the template:
   ```bash
   cp config.example.py config.py
   ```
   Open `config.py` in a text editor and set your `SUPABASE_BASE_URL`.

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## ⚙️ Configuration

We separate **global settings** (private) from **album-specific settings** (dynamic).

### 1. The `config.py` file (Global/Private)
This file is for settings that stay the same across different albums, like your storage provider's URL. **This file is ignored by Git** to prevent leaking your private API endpoints or bucket URLs.
- **`SUPABASE_BASE_URL`**: The base public URL for your image bucket.

Example:
```python
SUPABASE_BASE_URL = "https://your-project.supabase.co/storage/v1/object/public/product_images/"
```

### 2. Command Line Arguments (Album-Specific)
Data that changes with every run (like the folder name or the product ID) should **not** be in the config file. Passing them as arguments allows you to process multiple albums without constantly editing your code files.

- `--pwd`: The password for the current album.
- `--pid`: Relational ID for your database entry.
- `--path`: The subfolder in your bucket (e.g., `category/brand/item`).
- `--sql`: Toggle this flag to generate the `.sql` script.

---

## 🚀 Usage Examples

The script is highly flexible. You can run it in "Download Only" mode or "SQL + Download" mode.

### 1. Download Only (Standard)
If you just want to save the images in the `downloaded_images` folder:
```bash
python main.py "https://yupoo-album-url.com/xxx"
```

### 2. Download + SQL Generation
If you need to generate a `.sql` file to import images into your database:
```bash
python main.py "https://yupoo-album-url.com/xxx" --sql --pid 123 --path "category/product-name"
```
*   `--sql`: Flag to enable SQL generation.
*   `--pid`: The `product_id` to use in the SQL statements.
*   `--path`: The storage path where you plan to host the images (e.g., Supabase bucket path).

### 3. Password Protected Albums
If the album requires a password:
```bash
python main.py "URL_HERE" --pwd "123456"
```

---

## ⚙️ How it works

1.  **HTML Parsing**: The script visits the album URL, sends the password if required, and parses the HTML using BeautifulSoup to find all `div.image__main` elements.
2.  **Referer Mapping**: For each image, it calculates the correct Referer URL (usually the single image view page on Yupoo).
3.  **Downloading**: Images are downloaded one by one and saved to `downloaded_images/`.
4.  **SQL Creation**: If `--sql` is enabled, the script builds a list of `INSERT` statements using a predefined template.

---

## ⚠️ Disclaimer

This tool is for educational purposes and personal use only. Please respect the terms of service of any website you scrape. The author is not responsible for any misuse of this tool.

---

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details.
