---
description: "Create or update a polished, fact-grounded project case-study page for Tyler Huffmire's portfolio"
name: "Create Project Case Study"
argument-hint: "Project name, slug, and any confirmed facts to include"
agent: "agent"
---

Create or update a professional project detail page for this portfolio project:

${input:project:Provide the project name, URL slug, and any confirmed facts, role, methods, tools, and results.}

Follow these requirements:

- Create the page at `projects/<slug>/index.html`, using the shared `projects/project.css` stylesheet and the existing case-study layout.
- Keep the page visually consistent with the portfolio: restrained navy accents, neutral backgrounds, strong typography, responsive layout, and clear navigation back to `/#projects`.
- Make the shared page header sticky at the top. Its top-left `Tyler Huffmire` brand link must remain visible while scrolling and point explicitly to `../../index.html`; links to the home page's projects section must use `../../index.html#projects`.
- Include a descriptive page title and meta description, project title and category, a concise overview, and relevant project details and tags.
- Use only facts supplied in the project information or already present in the portfolio. Never invent outcomes, measurements, responsibilities, dates, methods, safety claims, or performance results.
- If key information is missing, make a polished “Case study in progress” section that identifies the type of details to be added, without displaying raw TODOs or bracketed placeholders.
- Do not add broken image references. Use a provided project image only when its path is confirmed to exist; otherwise use the shared text-led hero treatment.
- Add or update the matching project card in `index.html` as one full-card link to `./projects/<slug>/index.html` (include the literal `index.html`; do not link only to the project directory). The image, title, description, tags, and “View project” treatment must all be inside that single link; do not nest links. Preserve existing project description and tags unless the user supplied corrections.
- Keep the HTML semantic and accessible, use relative links that work on GitHub Pages with the custom domain, and avoid JavaScript unless it is necessary.
- Verify the entire project card links directly to the new `index.html` file and that the page's stylesheet, sticky brand link, and return-to-projects link resolve correctly.
