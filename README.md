# AI for Recipe Scaling Guide

A beginner-friendly manual for home cooks and bakers. Use AI to scale recipes, convert measurements, substitute ingredients, reduce food waste, and plan meals around pantry items.

Written in warm, plain English with step-by-step guidance and printable checklists. No hype, no coding required.

## What's Included

- **5 comprehensive guides** (Markdown and HTML)
  - Getting Started with AI for Cooking
  - Scaling Recipes with AI
  - Converting Measurements with AI
  - Ingredient Substitution with AI
  - Reducing Food Waste & Pantry Planning with AI
- **Printable checklists** for each topic
- **Static HTML site** for offline browsing

## Usage

### Read the Guides Online

Open any `.html` file in the `site/` folder in your web browser:

```bash
# On macOS
open site/index.html

# On Linux
xdg-open site/index.html

# On Windows (PowerShell)
Start-Process site/index.html
```

Or simply double-click `site/index.html` in your file explorer.

### Read the Markdown Files

Open any `.md` file in the `docs/` folder with your preferred text editor or Markdown viewer:

```bash
# View in terminal
cat docs/getting-started.md

# View with a pager
less docs/recipe-scaling.md

# Open in VS Code
code docs/
```

### Print the Checklists

The `site/checklists.html` page is optimized for printing. Open it in your browser and print:

```bash
# On macOS
open site/checklists.html
# Then press Cmd+P to print

# On Linux
xdg-open site/checklists.html
# Then press Ctrl+P to print

# On Windows
Start-Process site/checklists.html
# Then press Ctrl+P to print
```

### Use with AI Tools

Each guide includes copy-paste ready prompts. To use them:

1. Open your preferred AI chat tool (free tier works fine)
2. Copy a prompt from any guide
3. Paste it into the chat
4. Follow the AI's response and ask follow-up questions as needed

**Example prompt from the Scaling Recipes guide:**

```
I'm pasting a recipe below. It serves 6 people. I need to scale it to serve 4 people instead. Here is the recipe:
[paste recipe text here]
```

### Quick Start

1. Open `site/index.html` in your browser
2. Click "Getting Started with AI for Cooking" to begin
3. Work through each section at your own pace
4. Print `site/checklists.html` for your kitchen

## Project Structure

```
ai-for-recipe-scaling-guide/
├── idea.md                    # Project idea and verdict
├── README.md                  # This file
├── LICENSE                    # MIT License
├── docs/                      # Markdown source files
│   ├── getting-started.md
│   ├── recipe-scaling.md
│   ├── measurement-conversion.md
│   ├── ingredient-substitution.md
│   └── food-waste-pantry-planning.md
└── site/                      # Static HTML site
    ├── index.html
    ├── getting-started.html
    ├── recipe-scaling.html
    ├── measurement-conversion.html
    ├── ingredient-substitution.html
    ├── food-waste-pantry-planning.html
    └── checklists.html
```

## Requirements

- A web browser (for HTML site)
- Any AI chat tool with a free tier
- No coding, no installation, no account required beyond the AI tool

## License

MIT License — Copyright (c) 2026 Asdale Dynamics, LLC

See [LICENSE](LICENSE) for full terms.

## Credits

Created by Asdale Dynamics, LLC — beginner-friendly AI education, books, guides, and practical tools.