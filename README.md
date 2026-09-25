# Portfolio Website Template

A modern, responsive portfolio website template that can be easily customized for anyone's use. This single-page portfolio displays projects with images, descriptions, and links in a clean, professional layout.

## Development

This portfolio website was developed using **Cursor AI IDE**, an AI-powered code editor that significantly accelerated the development process. The AI assistant helped with generating responsive layouts, implementing dynamic content loading, creating flexible image galleries, and ensuring cross-browser compatibility.

The entire project is built with vanilla HTML, CSS, and JavaScript, no frameworks or build tools required, making it easy to deploy and customize.

## Features

- Fully responsive design for all devices
- Easy configuration through JSON and text files
- Support for PNG, GIF, and JPG images, plus embedded PDF documents
- Click a PDF to open the file in a new tab
- Automatic grid layouts for images
- Rich project descriptions with image annotations
- Optional GitHub repository links
- PDF export functionality
- No build process required

## Quick Setup

### Personalize Content

Edit `index.html` to update:
- Your name, title, and bio in the hero section
- Contact information (email, phone, location)
- Social media links

### Customize Styling

Modify the CSS in `index.html` to change colors, fonts, and layout. The default theme approximates
the UniFi / Ubiquiti dark console look: a near-black page, lifted card surfaces separated by thin
1px borders instead of shadows, white headings over grey body text, and a single blue accent on
every interactive element. Type is IBM Plex Sans, loaded from Google Fonts in the `<head>` with a
system sans-serif fallback stack.

Every colour, radius and accent is a custom property in the `:root` block at the top of the
stylesheet, so retheming means editing that one block rather than hunting through rules:

```css
--ui-bg: #141517;          /* page */
--ui-surface: #1d1f23;     /* cards and hero */
--ui-border: #32353b;      /* 1px dividers */
--ui-accent: #006fff;      /* fills: buttons, chips */
--ui-accent-text: #3d8bff; /* the same blue as text on a dark surface */
```

The hero carries a slight diagonal wash drawn from IBM's Carbon palette - Blue 90 into Blue 100,
with a hint of Purple 70 at the far corner, the dark end of IBM's signature blue-to-purple. It is
deliberately built from the dark end of the ramp so it tints the surface without lifting it enough
to cost text contrast.

### Add Projects

1. Create a folder for each project in the `projects/` directory
2. Add your images (PNG, GIF, or JPG) or documents (PDF) to each project folder
3. Create a `description.txt` file with your project description
4. Update `projects/projects.json` with project details:

```json
[
    {
        "id": "project-folder-name",
        "title": "Project Title",
        "purpose": "Company or Personal Project",
        "githubLink": "https://github.com/username/repo",
        "images": ["image1.png", "image2.gif", "datasheet.pdf"]
    }
]
```

### PDF Files

Any entry in `images` that ends in `.pdf` is rendered as a document tile instead of an
image. The first page is drawn as a preview (via [pdf.js](https://mozilla.github.io/pdf.js/),
loaded from cdnjs only when a project actually contains a PDF), and the tile is labeled with
a `PDF` badge and its page count. PDFs are lettered and described in `description.txt`
exactly like images.

Clicking a PDF tile opens the file in a new tab, where the browser's own PDF viewer
handles paging, zoom, printing, and downloading. Image tiles are not clickable.

### Project Descriptions

In each project's `description.txt` file, write your main description followed by image-specific notes using letters (a., b., c., etc.) or the format "Image 1:", "Image 2:", etc.

## Project Structure

```
.
├── index.html
├── projects/
│   ├── projects.json
│   └── project-name/
│       ├── images...
│       └── description.txt
```

Feel free to use this portfolio template for your own projects!
