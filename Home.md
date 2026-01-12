# Pandoc Markdown to PDF Utility — Wiki

Welcome to the **Pandoc Markdown to PDF Utility Wiki**.  
This wiki documents installation, usage, themes, and best practices for producing **print-quality PDFs from Markdown** using **Pandoc and Paged.js**.

---

## 🧭 Navigation

- Home
- Getting Started
- Installation
- Usage Guide
- Themes
- Markdown Guidelines
- Header &amp; Footer System
- Troubleshooting
- Roadmap

---

## 🏠 Overview

**Pandoc Markdown to PDF Utility** is a Windows-based automation tool that converts Markdown documents into **professional, print-ready PDFs** using:

- **Pandoc** — document conversion
- **Paged.js** — CSS-based pagination
- **Theme-based CSS** — consistent visual styling

It is optimized for:

- 🎓 Teaching materials
- 📄 Academic documents
- 🧑‍💻 Technical manuals
- 📘 Structured documentation

The utility emphasizes **layout correctness and stability**, especially for:
- Ordered, unordered, and task lists
- Code blocks and line breaks
- Headers, footers, and pagination

---

## 🚀 Versions

- **Current Stable:** v2.1.0  
- **Planned Next:** v2.2.0

---

## 📥 Getting Started

### Quick Start

```bat
export_v2.bat "document.md"
```

</code></pre><p>This command generates:</p><pre><code class="language-text">document.pdf
</code></pre><p>Using the default <strong>professional</strong> theme.</p><hr><h2>🧰 Installation</h2><h3>Requirements</h3><p>Ensure the following tools are installed and available in your system <code inline="">PATH</code>:</p><ul><li><p><strong>Pandoc</strong> ≥ 3.x<br><a href="https://pandoc.org/installing.html">https://pandoc.org/installing.html</a></p></li><li><p><strong>Node.js</strong> ≥ 18</p></li><li><p><strong>Paged.js CLI</strong></p><pre><code class="language-bash">npm install -g pagedjs-cli
</code></pre></li></ul><hr><h2>⚙️ Usage Guide</h2><h3>Basic Export</h3><pre><code class="language-bat">export_v2.bat "file.md"
</code></pre><h3>Specify Theme</h3><pre><code class="language-bat">export_v2.bat "file.md" --theme academic
</code></pre><h3>Set Author Name</h3><pre><code class="language-bat">export_v2.bat "file.md" --author "Mr. SET Yuth"
</code></pre><h3>Disable Table of Contents</h3><pre><code class="language-bat">export_v2.bat "file.md" --no-toc
</code></pre><h3>Disable Syntax Highlighting</h3><pre><code class="language-bat">export_v2.bat "file.md" --no-highlight
</code></pre><hr><h2>🎨 Themes</h2><p>The utility includes multiple built-in themes.</p>
Theme | Description
-- | --
professional | Default corporate-style theme
academic | Serif fonts, thesis-friendly
modern | Bold colors, modern design
minimal | Clean, distraction-free layout

<hr><h2>🛠️ Troubleshooting</h2><h3>PDF Not Generated</h3><ul><li><p>Verify <code inline="">pandoc</code> is available in <code inline="">PATH</code></p></li><li><p>Ensure <code inline="">pagedjs-cli</code> is installed globally</p></li><li><p>Confirm the selected theme file exists</p></li></ul><h3>Layout Issues</h3><ul><li><p>Check Markdown syntax</p></li><li><p>Avoid mixing tabs and spaces in lists</p></li><li><p>Always use fenced code blocks</p></li></ul><hr><h2>🔮 Roadmap</h2><h3>Planned for v2.2.0</h3><ul><li><p>Improved list edge-case handling</p></li><li><p>Optional base theme (<code inline="">base.css</code>) for theme inheritance</p></li><li><p>Enhanced code wrapping for very long lines</p></li><li><p>Cleaner CSS organization</p></li><li><p>Optional Lua filter for advanced Markdown normalization</p></li></ul><blockquote><p>v2.2.0 is a <strong>planned release</strong> and not yet available.</p></blockquote><hr><h2>📄 License</h2><p>This project is intended for <strong>educational and internal use</strong>.<br>You may modify and redistribute it within your organization.</p><hr><h2>🙌 Credits</h2><ul><li><p><strong>Pandoc</strong> — Universal document converter</p></li><li><p><strong>Paged.js</strong> — Print-quality CSS pagination</p></li><li><p><strong>Pygments</strong> — Syntax highlighting</p></li></ul><hr><p><strong>Happy exporting! 🎓📄