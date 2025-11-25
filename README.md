# Azure Document Intelligence - Invoice Analysis

This project demonstrates how to use Azure AI Document Intelligence (formerly Form Recognizer) to analyze and extract data from invoice PDFs using Python.

## 📋 Prerequisites

- Python 3.8 or later
- An Azure subscription
- An Azure AI Document Intelligence resource

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd AzureDocumentIntelligence
```

### 2. Set Up Azure Document Intelligence Resource

1. Go to the [Azure Portal](https://portal.azure.com)
2. Create a new **Document Intelligence** resource
3. Once created, navigate to **Keys and Endpoint** section
4. Copy your **Endpoint** and **Key** (you'll need these in the next step)

### 3. Configure Environment Variables

Create a `.env` file in the project root directory:

```bash
touch .env
```

Add your Azure credentials to the `.env` file:

```env
AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT=your_endpoint_here
AZURE_DOCUMENT_INTELLIGENCE_KEY=your_key_here
```

**⚠️ Important:** Never commit the `.env` file to version control. It's already included in `.gitignore`.

### 4. Set Up Python Virtual Environment

#### Option A: Using venv (Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # On Linux/Mac
# or
venv\Scripts\activate     # On Windows
```

#### Option B: Using system Python (Not Recommended)

If you see an "externally-managed-environment" error, you **must** use a virtual environment as shown in Option A.

### 5. Install Dependencies

Once the virtual environment is activated, install the required packages:

```bash
pip install -r requirements.txt
```

### 6. Add Your PDF Files

Place your invoice PDF files in the `pdf/` directory:

```bash
# Your PDF files should be in the pdf/ folder
# Example: pdf/invoice.pdf
```

Update the `pdf_path` variable in `main.py` if needed:

```python
pdf_path = "pdf/your_invoice_file.pdf"
```

### 7. Run the Application

```bash
python main.py
```

## 📁 Project Structure

```
AzureDocumentIntelligence/
├── main.py              # Main application script
├── requirements.txt     # Python dependencies
├── .env                # Environment variables (create this)
├── pdf/                # Directory for invoice PDFs
│   └── *.pdf           # Your invoice files
├── venv/               # Virtual environment (created during setup)
└── README.md           # This file
```

## 📦 Dependencies

- `python-dotenv==1.0.0` - Environment variable management
- `azure-ai-documentintelligence==1.0.0b1` - Azure Document Intelligence SDK
- `azure-core==1.29.5` - Azure core library

See `requirements.txt` for the complete list including transitive dependencies.

## 🔍 What the Application Does

The application analyzes invoice PDFs and extracts the following information:

- **Vendor Information**: Name, Address, Address Recipient
- **Customer Information**: Name, ID, Address, Address Recipient
- **Invoice Details**: Invoice ID, Invoice Date, Due Date
- **Payment Information**: Invoice Total, Amount Due, Previous Unpaid Balance
- **Line Items**: Item descriptions, quantities, unit prices, amounts
- **Tax Information**: Total tax, tax details

Each extracted field includes a confidence score indicating the accuracy of the extraction.

## 🛠️ Troubleshooting

### Virtual Environment Issues

If you get an "externally-managed-environment" error:

1. Make sure you've created a virtual environment: `python3 -m venv venv`
2. Activate it: `source venv/bin/activate`
3. You should see `(venv)` in your terminal prompt
4. Then run: `pip install -r requirements.txt`

### Missing Dependencies

If you encounter import errors, ensure all dependencies are installed:

```bash
pip install -r requirements.txt --upgrade
```

### Authentication Issues

- Double-check your endpoint and key in the `.env` file
- Ensure there are no extra spaces or quotes around the values
- Verify your Azure resource is active and accessible

### File Not Found Errors

- Verify your PDF file exists in the `pdf/` directory
- Check the file path in `main.py` matches your PDF filename

## 📚 Additional Resources

- [Azure Document Intelligence Documentation](https://learn.microsoft.com/azure/ai-services/document-intelligence/)
- [Python SDK Quickstart](https://learn.microsoft.com/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api?pivots=programming-language-python)
- [Prebuilt Invoice Model](https://learn.microsoft.com/azure/ai-services/document-intelligence/concept-invoice)

## 🔒 Security Best Practices

- Never commit your `.env` file or Azure credentials to version control
- Use Azure Key Vault for production environments
- Rotate your keys regularly
- Follow the principle of least privilege when assigning Azure permissions

## 📝 License

This project is for educational and demonstration purposes.

## 👤 Author

Ajmi

---

**Note**: This project uses the beta version (1.0.0b1) of the Azure AI Document Intelligence SDK. Check for updates and stable releases for production use.
