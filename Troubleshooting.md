# Troubleshooting & FAQ

If you run into any issues while installing or running RedactAI, check the common solutions below.

## Common Issues

### 1. The application will not open on macOS
**Symptom:** You double-click the extracted app, and macOS says the file is "damaged" or cannot be opened.
**Solution:** This happens because the app is not signed through the Apple Developer program, and macOS places it in quarantine. To fix this, open your Terminal and run:
```bash
xattr -cr /path/to/your/extracted/RedactAI_executable