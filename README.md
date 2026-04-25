# PPT Generator Tool

This tool allows you to generate PowerPoint presentations from text content using a three-step process:

1. Generate a simple outline from raw content
2. Refine the outline into a detailed presentation structure
3. Generate a `deck.json` file that can be viewed with the Vue frontend

## Skills

The tool uses a Trae AI Skill located in `.trae/skills/ppt-gen/` with the following commands:

### `/app:outline <content>`
Generates a simple PPT outline from the provided text content.
- Output: `outline_*.md` (where * is a timestamp)
- Usage: `/app:outline Your detailed content here...`

### `/app:refine <outline_file>`
Refines a simple PPT outline into a more detailed and polished version.
- Output: `refine_*.md` (where * is a timestamp)
- Usage: `/app:refine outline_1234567890.md`

### `/app:gen <refine_file>`
Generates a `deck.json` file from the refined markdown outline.
- Output: `deck.json`
- Usage: `/app:gen refine_1234567890.md`

## Vue Frontend

The frontend is a Vue application that displays the generated presentation from `deck.json`.

### Setup

1. Install dependencies:
```bash
cd frontend
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (usually http://localhost:5173 or similar)

### Features

- Slide navigation (next/previous buttons)
- Slide thumbnails for quick access
- Speaker notes display
- Responsive design

## Workflow Example

1. Start with your raw content (e.g., meeting notes, report, etc.)
2. Generate an outline: `/app:outline Your meeting notes here...`
3. Refine the outline: `/app:refine outline_20231225120000.md`
4. Generate deck.json: `/app:gen refine_20231225120001.md`
5. Run the Vue frontend: `cd frontend && npm run dev`
6. View the presentation in your browser

## File Formats

### Outline Markdown (outline_*.md)
Simple structure with main sections and key points.

### Refined Markdown (refine_*.md)
Detailed structure with slide titles, speaker notes, visual suggestions, and content organization.

### deck.json
JSON format containing all presentation data, compatible with the Vue frontend.

## Customization

You can customize the presentation by editing the generated markdown files before running the `/app:gen` command.
