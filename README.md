📄 PP-Structure V3

PP-Structure V3 is a document layout analysis tool from PaddleOCR that automatically extracts tables, text blocks, and charts from PDFs, scanned images, and complex documents. It focuses on document structure understanding, making unstructured documents machine-readable.

✨ Key Features

📑 Table Detection & Extraction – Converts financial statements, invoices, and bank statements into structured tabular data.

✍️ Text Block Segmentation – Separates headings, paragraphs, and content.

🖼 Layout & Image Analysis – Identifies images and document formatting.

🔄 Multiple Output Formats – Supports JSON, Markdown, CSV, and Excel export.

🚀 Example Usage
from pathlib import Path
from paddleocr import PPStructureV3

input_file = "sample.pdf"
output_path = Path("./output")

pipeline = PPStructureV3()
output = pipeline.predict(input=input_file)

print(output)  # JSON/Markdown structured output

📦 Output Example
[
  {
    "Post Date": "31-Dec-2024",
    "Debit/Credit": "Credit",
    "Amount (HKD)": "22,493.00",
    "Transaction Details": "EVERPROSINTERNA 1231PAY...",
    "Transaction": "Type 7007",
    "Processing": "Branch"
  }
]

🔧 Use Cases

Bank statement → export as structured CSV/Excel

Invoice → extract line items

Research papers → separate text and tables

Official forms → automate digitization
