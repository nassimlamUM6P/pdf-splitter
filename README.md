# PDF Splitter by Page Ranges

A Streamlit web application that allows you to split PDF files by specifying page ranges, with options for password protection and individual part downloads.

![App Screenshot](app_screenshot.png) 
## Features

- **Page Range Splitting**: Split PDFs into multiple parts using custom page ranges
- **Preview Functionality**: View page previews before splitting
- **Password Protection**: Optionally encrypt output PDFs with passwords
- **Flexible Download Options**:
  - Download all parts as a single ZIP file
  - Download individual parts separately
- **Custom Naming**: Choose from multiple file naming formats
- **Summary File**: Optional text file with split information

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/pdf-splitter.git
   cd pdf-splitter
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Install Poppler (required for PDF to image conversion):
   - **Windows**: Download from [poppler-for-windows](https://github.com/oschwartz10612/poppler-windows/releases/) and add to PATH
   - **Mac**: `brew install poppler`
   - **Linux**: `sudo apt-get install poppler-utils`

## Usage

1. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```

2. In your web browser:
   - Upload a PDF file
   - Preview pages to verify content
   - Define page ranges to split
   - Configure advanced options (password protection, naming format)
   - Download the results

## Configuration

Edit the following in `app.py` if needed:
- `POPPLER_PATH` - Set your Poppler binary path if not in system PATH
- Default file naming formats
- Preview image sizes

## Requirements

- Python 3.7+
- Streamlit
- PyPDF2
- pdf2image
- Pillow
- poppler-utils (system package)

## Contributing

Contributions are welcome! Please open an issue or pull request for any:
- Bug fixes
- Feature requests
- Documentation improvements

## License

MIT License - See [LICENSE](LICENSE) file for details

---
