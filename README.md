# Linejoin

[Open Linejoin](https://electronicguy97.github.io/linejoin/) · [한국어](README.ko.md)

Fix unwanted line breaks in text copied from a PDF. Paste plain text into **Original** to see the result immediately, or choose **Try an example**.

## Review and copy

- Linejoin adds a space at likely wraps and tries to preserve paragraphs, headings, lists, tables and code. Check the preview before copying. Korean particles can look like the end of a word even when the word continues on the next line.
- In **Review line breaks**, ↵ marks each original break. Start with **Uncertain**, then check **All breaks** for missed cases. Choose **Keep break**, **Space** or **Join**. The reset arrow restores the automatic choice. Visible hyphens stay. **Join & remove SHY** removes a soft hyphen at the break.
- Editing the original resets manual choices. After **Clear**, choose **Undo clear** before entering new text or loading an example to restore the original and your edits.
- Choose **Copy text**. If copying fails, copy the selected preview manually.

## Offline use and privacy

Open [index.html](index.html) on GitHub, choose **Download raw file**, then open the saved file in a modern browser. The file works offline on its own.

The hosted page loads from GitHub Pages. Linejoin processes text in your browser, without uploading it or saving it to persistent storage. Undo uses temporary page memory. The app never reads your clipboard automatically and writes to it only when you choose **Copy text**.
