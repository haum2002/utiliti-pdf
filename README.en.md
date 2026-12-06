# Utiliti PDF

**Status: Beta** — features, compatibility, and translations may change.

A collection of PDF and web utility tools designed to open directly in a browser without installing an app.

### Choose documentation language

[🇲🇾 Bahasa Melayu](README.md) · [🇬🇧 English](README.en.md) · [🇮🇩 Bahasa Indonesia](README.id.md) · [🇨🇳 中文](README.zh.md) · [🇸🇦 العربية](README.ar.md)

🌐 **Website:** https://haum2002.github.io/utiliti-pdf/

## About

Utiliti PDF combines PDF tools and general utilities in one HTML file. It uses HTML, CSS, and JavaScript, with required libraries embedded in the application file.

The `index.html` interface provides a language selector. Available choices and translation coverage depend on the application version; not every string, tool, or generated output should be assumed fully translated. The HTML document declares Malay (`ms`) as its language.

## Features and offline use

- Opens directly in a web browser; no app installation is required.
- Designed for phones and computers, subject to browser and device capabilities.
- Tools that support local processing handle files on the device.
- Download the complete `index.html` while online, then open it in a browser for offline use. Tools that do not require external services can work without a connection after download.
- No local server or manually configured sandbox is required. The browser still applies its own built-in security protections.

Not every tool or feature is guaranteed to work in every offline environment. Camera access, file sharing, workers, and local-file handling vary by operating system and browser. If an app preview blocks scripts, open the complete HTML file directly in a compatible browser. Being able to display HTML does not mean a browser supports every application feature.

Offline use and local processing are not absolute security guarantees. Review tool behavior and browser permissions before handling sensitive files.

## Usage

1. Visit https://haum2002.github.io/utiliti-pdf/ or download the complete HTML file for offline use.
2. Use the in-app language selector if available.
3. Choose a tool and select or paste files/data when prompted.
4. Follow the on-screen instructions and save the result.

For a local copy, choose **Code → Download ZIP** or run:

```bash
git clone https://github.com/haum2002/utiliti-pdf.git
```

## Privacy

Tools that implement local processing handle files on the device and do not send them to a server as part of that processing. This may not apply to every tool or external service. Check the tool's information before using confidential data.

## Project status and authorship

This project is in **beta**; features and compatibility may be incomplete or inconsistent across browsers and devices.

According to information supplied by the repository owner, the application source code was generated entirely by an AI agent, with no human-written code. This is a project attribution, not an independent audit of every file or embedded third-party library.

## Copyright and use

Copyright © 2026 haum2002. All rights reserved. Unless a file or notice says otherwise, no open-source license or permission to copy, modify, redistribute, republish, or otherwise use repository code is granted. Obtain written permission from the owner. This does not change rights granted by third-party licenses included in the project.

## Contributions

Suggestions and bug reports are welcome through [Issues](https://github.com/haum2002/utiliti-pdf/issues) and [Pull Requests](https://github.com/haum2002/utiliti-pdf/pulls). Discuss contribution terms with the owner before submitting changes intended to be licensed differently.
