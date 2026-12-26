Welcome to Team GhostMaker's GitHub

<details>

<summary><strong>Additional projects: AI tools and LXQt desktop improvements</strong></summary>

### AI Tools

We'd like people to get our improvements directly from the original projects, so we've submitted pull requests to both [Convolvger](https://github.com/fahadbilalsaleem/convolvger/pulls?q=is%3Apr+author%3Amekineer-com) and [MarkItDown](https://github.com/microsoft/markitdown/pulls?q=is%3Apr+author%3Amekineer-com).

#### [Convolvger](https://github.com/mekineer-com/convolvger/tree/local/shared-reader)

Give Convolvger a shared link for an AI chat and it turns the chat into Markdown. Our fork preserves tables and lets you omit tool calls and their results. It can also use Firefox to open shared conversations from Claude, Perplexity and Google AI Mode.

Supported AI platforms: ChatGPT, Claude, Gemini, Grok, DeepSeek, Kimi, Qwen, Perplexity and Google AI Mode (experimental).

#### [MarkItDown](https://github.com/mekineer-com/markitdown/tree/local/alpine-pdf-links)

Microsoft's MarkItDown converts PDFs, Word documents, spreadsheets and other files to Markdown. Our fork links the extracted text back to each original PDF page, so AI agents can inspect figures, diagrams and tables that Markdown fails to reproduce. We also made file type detection with Magika optional so we could run MarkItDown on Alpine Linux.

### LXQt Desktop Improvements

Features:

- [LXQt Quick Folders](https://github.com/mekineer-com/lxqt-quick-folders) shares recent folders across the Open and Save dialogs of different applications. A button in PCManFM-Qt takes you to the last folder where you opened or saved a file.

Critical Fixes:

- [libfm-qt](https://github.com/mekineer-com/libfm-qt/tree/fix-hidden-tree-deletions-alpine-2.3) is the library behind PCManFM-Qt. Our version fixes a crash when loading file information and speeds up browsing Google Drive through rclone by skipping custom icon checks for each subfolder.

Supporting files:

- [QTermWidget](https://github.com/mekineer-com/qtermwidget) is the terminal component we use in [NTerminal](https://github.com/mekineer-com/nterminal). Our version keeps lines from disappearing when a program scrolls several lines at once.

</details>
