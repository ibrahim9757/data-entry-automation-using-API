# 🧾 Image to Excel Table Automation using OCR.space API

This Python project automates the process of converting table-based images (e.g., bills, receipts, forms) into Excel spreadsheets using the [OCR.space API](https://ocr.space/OCRAPI). It is particularly useful for data entry tasks where structured table data is stored in images.

---

## 📂 Project Structure

data-entry-automation/
├── input/ ← Put your image files here (.jpg, .jpeg, .png)
├── output/ ← Excel files will be saved here after processing
├── main.py ← Main Python script (code that runs the automation)
└── README.md ← Project documentation

yaml
Copy
Edit

---

## ⚙️ Requirements

- Python 3.7+
- Packages: `requests`, `pandas`, `openpyxl`

Install required packages with:

```bash
pip install requests pandas openpyxl
🔐 Get Your API Key
This project uses the OCR.space API to extract text from images.

Visit https://ocr.space/OCRAPI

Sign up and get your free API key

Replace the api_key in main.py with your key:

python
Copy
Edit
api_key = 'your_ocr_space_api_key_here'
🚀 How to Use
Place all your image files (tables, receipts, bills, etc.) in the input/ folder.

Run the script:

bash
Copy
Edit
python main.py
The program will:

Read each image from the input folder

Send it to OCR.space API with table detection enabled

Extract text and structure it into rows

Save the structured result into an Excel file in the output/ folder

📌 Notes
Supported image formats: .jpg, .jpeg, .png

The OCR accuracy is approximately 90% depending on image quality and clarity of the table.

The OCR engine used is Engine 2 (better for tables).

Excel files are saved using the same name as the image, with .xlsx extension.

🧠 Behind the Scenes
The script sends a POST request to the OCR.space API.

It uses the isTable=True parameter to detect and format tables.

Parsed text is processed line by line and split into rows.

pandas.DataFrame is used to organize the text into tabular format.

The result is exported using to_excel() function.

🤝 Credits
Built with ❤️ by Mohammed Ibrhaim
