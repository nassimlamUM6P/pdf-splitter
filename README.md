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

**Note**: For production deployment, consider using services like Streamlit Sharing, Heroku, or AWS.
```

### Additional recommendations for your repo:

1. Create a `requirements.txt` file with:
   ```
   streamlit
   PyPDF2
   pdf2image
   pillow
   ```

2. Add a `.gitignore` file for Python:
   ```
   __pycache__/
   *.py[cod]
   *$py.class
   .Python
   build/
   develop-eggs/
   dist/
   downloads/
   eggs/
   .eggs/
   lib/
   lib64/
   parts/
   sdist/
   var/
   wheels/
   *.egg-info/
   .installed.cfg
   *.egg
   .ipynb_checkpoints
   *.ipynb
   *.env
   *.venv
   env/
   venv/
   ENV/
   env.bak/
   venv.bak/
   .spyderproject
   .spyproject
   .DS_Store
   ```

3. Add a screenshot of your app (save as `screenshot.png` in the repo)

4. For deployment instructions, you might want to add:
   ```markdown
   ## Deployment

   ### Streamlit Sharing
   1. Create a Streamlit account
   2. Connect your GitHub repository
   3. Deploy!

   ### Local Network Access
   Run with:
   ```bash
   streamlit run app.py --server.port 8501 --server.address 0.0.0.0
   ```
   ```

This README provides clear installation instructions, feature overview, and usage examples that will help users understand and use your PDF Splitter application.