# Adding New Languages

To add support for a new language, follow these steps:

1. **Create a New Folder:**  
   Under the `locales` directory, create a new folder using the appropriate ISO language code (e.g., `de` for German).

2. **Set Up the Directory Structure:**  
   Inside your new folder, create a subdirectory named `LC_MESSAGES`.

3. **Add the Translation File:**  
   Create a `messages.po` file within the `LC_MESSAGES` folder. Use the same keys and structure as the existing locale files to ensure consistency.

4. **Translate System Instructions:**  
   Translate the `system_instructions.json` file located in the `locales` directory, maintaining the original structure and context.

5. **Translate Setup & Start Scripts Messages:**  
   Translate the `setup_instructions.json` file and update `setup.bat` to include the new language option in the language selection section.

6. **Compile the File:**  
   Use `msgfmt` to compile the `messages.po` file into a `messages.mo` file:
   ```bash
   msgfmt locales/de/LC_MESSAGES/messages.po -o locales/de/LC_MESSAGES/messages.mo