# Installation & Setup

RedactAI is built to run entirely locally on your machine, ensuring maximum privacy for your sensitive documents. 

## Prerequisites (Important)
Before running RedactAI, you must install **Tesseract OCR** on your system. The application relies on this engine to accurately detect and extract text from your images. 

* **Windows:** Download and run the latest [Tesseract installer for Windows](https://github.com/UB-Mannheim/tesseract/wiki).
* **macOS:** The easiest way to install Tesseract is via Homebrew. Open your terminal and run: 
  `brew install tesseract`

*(Note: You do not need to install Python if you are using the standard release downloads below. The application comes pre-packaged with everything else it needs.)*

---

## Installation Guide
Once Tesseract is installed, you can download and run the pre-built application.

1. Navigate to the **Releases** page of this repository.
2. Download the artifact for your operating system:
   * **Windows:** Download the `.zip` archive.
   * **macOS:** Download the `.tar.gz` archive.
3. Extract and Run:
   * **Windows:** Extract the `.zip` file, open the extracted folder, and double-click the `.exe` file to launch the application.
   * **macOS:** Extract the `.tar.gz` file. 
     * **Important macOS Step:** Because the app is not signed through the Apple Developer program, macOS will put it in "quarantine" and say the file is damaged or cannot be opened. To fix this, open your Terminal and remove the quarantine flag by running:
       ```bash
       xattr -cr /path/to/your/extracted/RedactAI_executable
       ```
       *(Make sure to replace the path above with the actual location of your downloaded file). Once run, you can double-click the executable to launch the app normally.*