# Reviewing & Manual Edits

RedactAI is built with a "human-in-the-loop" philosophy. While the AI engine is highly accurate at finding sensitive information, you always retain full control over the final output. 

Once the automated detection phase is complete, the application will transition to the **Review Screen**. Here is how to finalize your document.

### 1. Verifying AI Suggestions
The AI will place bounding boxes over everything it identified as sensitive based on your current settings. 
* Take a moment to scan the document.
* If a box successfully covers the target text (like a name or address), simply leave it alone. By default, active boxes will be permanently masked upon export.

### 2. Disabling Incorrect Boxes
If the AI accidentally flagged safe information (a false positive), you can easily exclude it from the final redaction.
* **Disable/Remove:** Simply click to disable or remove the incorrect box. That area will remain visible in your final image.

### 3. Drawing Manual Boxes
If the AI missed a piece of sensitive information (a false negative), you can easily mask it yourself.
* **Draw:** Click and drag your mouse over the exposed text or image area to draw a brand-new redaction box. 
* You can draw as many manual boxes as you need to ensure all confidential data is completely covered.

### Finalizing
Take one last look at the document. Once every piece of confidential information is covered by an active box, you are ready to generate the final, secure file.

---
**Next up:** Learn how to safely save your work in the [Secure Export](Secure-Export) guide.