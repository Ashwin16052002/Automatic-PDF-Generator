# Automatic PDF Generator

A simple Python-based **Automatic PDF Generator** that creates a structured PDF document from topic information stored in a CSV file.

The project uses **Pandas** to read the input data and **FPDF** to dynamically generate an A4 PDF. Each topic can be assigned a specific number of pages, allowing the program to automatically create the required page structure.

## 📌 Features

* 📄 Automatically generates PDF documents
* 📊 Reads topic information from a CSV file
* 🐍 Built using Python
* 📑 Supports multiple pages for each topic
* 🖨️ Generates A4-sized PDF documents
* 🔢 Automatically creates pages based on the `Pages` value
* ✏️ Adds topic headings and page footers
* ⚡ Simple and lightweight implementation

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Used for reading and processing CSV data
* **FPDF** – Used for creating and formatting the PDF
* **CSV** – Used as the input data source

## 📂 Project Structure

```text
Automatic-PDF-Generator/
│
├── main.py
├── topics.csv
├── requirements.txt
├── .gitignore
└── output.pdf          # Generated after running the program
```

## 📋 Input File

The program uses `topics.csv` as its input file.

The CSV contains the following columns:

| Column  | Description                               |
| ------- | ----------------------------------------- |
| `Order` | Specifies the order of the topics         |
| `Topic` | Name of the topic                         |
| `Pages` | Number of pages to generate for the topic |

### Example

```csv
Order,Topic,Pages
1,Introduction,2
2,Python Basics,3
3,Data Structures,4
```

The `Pages` column determines how many pages are generated for each topic.

## ⚙️ How It Works

The application follows a simple workflow:

```text
topics.csv
     │
     ▼
Read CSV using Pandas
     │
     ▼
Process each topic
     │
     ▼
Create PDF pages using FPDF
     │
     ▼
Add topic heading and footer
     │
     ▼
Generate output.pdf
```

### 1. Read the CSV

The application loads `topics.csv` using Pandas:

```python
df = pd.read_csv("topics.csv")
```

### 2. Create the PDF

An A4 PDF document is created using FPDF:

```python
pdf = FPDF(
    orientation="p",
    unit="mm",
    format="A4"
)
```

### 3. Generate Pages

For every row in the CSV, the program creates the required number of pages based on the `Pages` column.

The first page contains the topic heading, while additional pages retain the topic information in the footer.

### 4. Save the PDF

After processing all topics, the generated document is saved as:

```text
output.pdf
```

## 🚀 Installation

### Prerequisites

Make sure Python is installed on your system.

Check your Python installation:

```bash
python --version
```

### Clone the Repository

```bash
git clone https://github.com/Ashwin16052002/Automatic-PDF-Generator.git
```

Navigate to the project directory:

```bash
cd Automatic-PDF-Generator
```

### Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The project uses FPDF and Pandas along with their required dependencies.

## ▶️ Usage

Make sure `topics.csv` is present in the project directory.

Then run:

```bash
python main.py
```

After successful execution, the generated PDF will be available as:

```text
output.pdf
```

## 📄 Generated PDF

The generated PDF contains:

* Topic title at the top of the first page
* A horizontal separator line
* Topic information in the footer
* Additional pages according to the specified page count
* A4 portrait page format

The PDF generation logic is implemented in `main.py`.

## 🔧 Customization

You can customize the generated PDF by modifying `main.py`.

For example, you can change:

### Font

```python
pdf.set_font(
    family="Times",
    style="B",
    size=25
)
```

### Page Format

```python
pdf = FPDF(
    orientation="p",
    unit="mm",
    format="A4"
)
```

### Output File Name

Change:

```python
pdf.output("output.pdf")
```

to:

```python
pdf.output("my_document.pdf")
```

## 💡 Possible Improvements

Future versions of this project could include:

* [ ] Add a graphical user interface
* [ ] Allow users to select the CSV file
* [ ] Allow users to select the output location
* [ ] Add custom PDF templates
* [ ] Add page numbers
* [ ] Add a table of contents
* [ ] Add images and logos
* [ ] Add customizable fonts and colors
* [ ] Add command-line arguments
* [ ] Add error handling for invalid CSV data
* [ ] Generate multiple PDF files automatically
* [ ] Add PDF preview functionality

## 📚 Use Cases

This project can be useful for automatically creating:

* Study material
* Notes
* Topic-based documents
* Project documentation
* Training material
* Reports
* Printable worksheets
* Structured learning documents

## 👨‍💻 Author

**Ashwin**

GitHub:
https://github.com/Ashwin16052002

## 📜 License

This project is available for educational and personal use.

---

⭐ If you find this project useful, consider giving the repository a star!
