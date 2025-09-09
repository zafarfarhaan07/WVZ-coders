⚖️ AI Legal Document Analyser
This project provides a Python-based tool for analyzing legal PDF documents. It's built using Gradio for a user-friendly interface and leverages powerful Hugging Face models, including IBM's Granite for reasoning and a fine-tuned T5 model for summarization.

The application can:

📜 Extract Text: Pull all text from a PDF document.

🔎 Simplify Text: Summarize complex legal text into plain English using the BillSum summarization model.

⚖️ Legal Reasoning: Analyze document clauses and identify potential risks or key points with the IBM Granite model.

🚨 Fraud Detection: Flag potential fraud indicators based on keywords (e.g., "without witness," "irrevocable").

📌 Clause Risk Analysis: Detect high-risk clauses like "without liability" or "perpetual."

🖊️ Signature & Seal Analysis: Identify mentions of signatures or seals in the text and count embedded images, which may represent scanned signatures.

🚀 How to Run
Clone the Repository

git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
cd your-repository-name

Install Dependencies
The project requires several libraries, including gradio, transformers, PyMuPDF, and reportlab. You can install them with pip:

pip install -q gradio PyMuPDF reportlab transformers pillow pdfplumber torch torchvision

Note: The torch and torchvision packages are used for the device_map="auto" feature to efficiently load the models.

Run the Application
Execute the Python script to launch the Gradio web interface.

python Legal Document Analyser.py

A local URL will be provided in your terminal, which you can open in your browser to interact with the analyzer.

🛠️ Project Structure
Legal Document Analyser.py: The main script containing the Gradio interface, model loading, and all document analysis functions.

🤝 Contributing
This is a powerful tool with lots of room for improvement. Contributions are welcome! Feel free to open issues or submit pull requests for new features, bug fixes, or enhancements to the analysis models.
