# Running Automated Redaction

At the core of RedactAI is an advanced, locally-run AI engine designed to automatically detect Personally Identifiable Information (PII) and other sensitive data within your images.

Here is how to use and customize the automated redaction process.

### How the AI Works
The moment you drag and drop a supported file into the application, the underlying optical character recognition (OCR) and Natural Language Processing (NLP) models go to work. 

Because RedactAI operates **100% locally**, your files are never sent to a cloud server for processing. The AI scans the image text and context to identify patterns that match sensitive information.


### The Detection Phase
While the AI is running, you will see a progress indicator in the detection view. Because processing is handled by your local hardware, the time it takes will depend on:
1. The resolution and size of the image.
2. The amount of text present in the document.
3. Your computer's processing power.

Once the progress bar completes, the engine will automatically draw temporary redaction boxes over the identified data and seamlessly transition you to the review screen.

---
**Next up:** The AI is smart, but human oversight is critical. Learn how to refine the AI's work in our [Reviewing & Manual Edits](Manual-Edits) guide.