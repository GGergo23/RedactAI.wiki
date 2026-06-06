# Known Limitations

RedactAI is built to be a robust, offline solution for securing your documents. However, because it relies on Optical Character Recognition (OCR) and Natural Language Processing (NLP), there are certain scenarios where the AI may struggle to detect sensitive information automatically.

Being aware of these edge cases will help you process your documents more effectively and know when to rely on the [Manual Edits](Manual-Edits) feature.

### 1. English Language Focus
RedactAI's current NLP model (`en_core_web_sm`) is specifically trained on English text. 
* **Impact:** While the OCR can read characters in many languages, the AI's ability to classify those characters as a "Person" or an "Address" will be significantly degraded for non-English documents.
* **Workaround:** For documents in other languages, you will need to rely heavily on manual redaction.

### 2. Low Resolution or Blurry Images
The AI can only read text that is clearly legible. 
* **Impact:** If an image is heavily compressed, pixelated, or out of focus, the OCR engine may misread characters (e.g., confusing an "O" for a "0"), which prevents the AI from recognizing it as sensitive data.
* **Workaround:** Always try to use the highest quality scans or source images available. 

### 3. Handwritten Text
RedactAI is optimized for typed, digital, and printed text.
* **Impact:** Cursive or messy handwriting is notoriously difficult for standard OCR engines to parse accurately. The engine is highly likely to miss handwritten PII.
* **Workaround:** Always manually review and redact handwritten notes or signatures.

### 4. Heavy Background Noise or Watermarks
* **Impact:** Text placed over complex backgrounds, heavy watermarks, or dark shadows can confuse the detection engine, leading to false negatives or improperly sized redaction boxes.

---
**Remember:** The AI is an assistant, not a replacement for human review. Always verify the AI's suggestions on the Review Screen before exporting your final secure document.