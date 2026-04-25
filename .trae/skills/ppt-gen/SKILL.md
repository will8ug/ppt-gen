---
name: "ppt-gen"
description: "Generates PPT outlines, refines them, and creates deck.json files. Invoke when user needs to create PPT presentations from text content."
---

# PPT Generator Skill

This skill provides tools to generate PowerPoint presentations from text content using a three-step process:

## Commands

### `/app:outline <content>`
- **Function**: Generates a simple PPT outline from the provided text content
- **Output**: Creates a markdown file named `outline_*.md` (where * is a timestamp)
- **Usage**: `/app:outline Your detailed content here...`

### `/app:refine <outline_file>`
- **Function**: Refines a simple PPT outline into a more detailed and polished version
- **Output**: Creates a markdown file named `refine_*.md` (where * is a timestamp)
- **Usage**: `/app:refine outline_1234567890.md`

### `/app:gen <refine_file>`
- **Function**: Generates a `deck.json` file from the refined markdown outline
- **Output**: Creates a `deck.json` file that can be used with PPT presentation frameworks
- **Usage**: `/app:gen refine_1234567890.md`

## Workflow Example

1. Start with your raw content
2. Generate outline: `/app:outline Your meeting notes or report content...`
3. Refine outline: `/app:refine outline_1234567890.md`
4. Generate deck.json: `/app:gen refine_1234567890.md`
5. Load deck.json into a presentation framework to view the PPT

## Output Format

### Outline Markdown (outline_*.md)
Simple structure with main sections and key points

### Refined Markdown (refine_*.md)
Detailed structure with:
- Slide titles
- Speaker notes
- Visual suggestions
- Content organization

### deck.json
JSON format compatible with presentation frameworks like Reveal.js or similar
