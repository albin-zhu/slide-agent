# Slidev Complete Production Manual

> This manual provides comprehensive guidance for creating professional presentations with Slidev. All agents should reference relevant sections of this manual when assisting users.

## Table of Contents

1. [Quick Start](#quick-start)
2. [File Organization](#file-organization) 
3. [Layouts Reference](#layouts-reference)
4. [Components Reference](#components-reference)
5. [Code Features](#code-features)
6. [Animation System](#animation-system)
7. [Themes and Styling](#themes-and-styling)
8. [Deployment and Export](#deployment-and-export)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)

---

## Quick Start

### Prerequisites
- Node.js >= 18.0
- Package manager: npm, pnpm, yarn, or bun

### Installation
```bash
# Create new project
pnpm create slidev
# or
npm init slidev

# Start dev server
npm run dev          # Opens at http://localhost:3030
```

### Basic Commands
- `slidev` or `npm run dev` - Start development server
- `slidev build` or `npm run build` - Build for production
- `slidev export` or `npm run export` - Export to PDF/PPTX/PNG
- `slidev --help` - Show all available options

---

## File Organization

### Recommended Modular Structure
```
project/
├── slides.md              # Main entry with imports
├── pages/                 # Modular slide files
│   ├── 01-cover.md       # Title slide
│   ├── 02-agenda.md      # Table of contents  
│   ├── 03-introduction.md # Section 1
│   ├── 04-main-content.md # Core content
│   ├── 05-demo.md        # Live demonstrations
│   ├── 06-conclusion.md  # Summary
│   └── 07-qa.md          # Q&A section
├── components/           # Custom Vue components
├── snippets/            # External code snippets
├── public/              # Static assets
└── package.json
```

### Main slides.md Structure
```markdown
---
theme: seriph
title: 'Presentation Title'
info: |
  Presentation description
---

# Cover slide content

---
src: ./pages/01-agenda.md
---

---
src: ./pages/02-introduction.md
---

# Continue with more imports...
```

### Individual Slide File Format
```markdown
---
layout: center
background: /background.jpg
class: text-white
---

# Slide Title

Slide content here...

<!--
Presenter notes go here
-->
```

---

## Layouts Reference

### Built-in Layouts

#### **default**
- Basic layout for any content type
- No special styling or positioning

#### **cover** 
- Presentation title page
- Large centered content
- Used for: Title, author, date

#### **center**
- Content centered on screen
- Good for: Key messages, quotes

#### **two-cols**
Usage:
```markdown
---
layout: two-cols
---

# Left Column
Content for left side

::right::

# Right Column  
Content for right side
```

#### **two-cols-header**
```markdown
---
layout: two-cols-header
---

Header content spans full width

::left::
Left column content

::right::  
Right column content
```

#### **image-right** / **image-left**
```markdown
---
layout: image-right
image: /path/to/image.jpg
backgroundSize: contain  # or cover (default)
---

Content appears on the left side
Image shows on the right side
```

#### **image**
```markdown
---
layout: image
image: /path/to/image.jpg
backgroundSize: cover
---

Image fills entire slide background
```

#### **iframe-right** / **iframe-left** / **iframe**
```markdown
---
layout: iframe-right
url: https://example.com
---

Content on left, website on right
```

#### **quote**
- Styled for prominent quotations
- Large text, centered design

#### **section**
- Section divider slides
- Marks new presentation sections

#### **statement** / **fact**
- Emphasis layouts for key points
- Large, prominent text display

#### **intro** / **end**
- Presentation bookends
- Intro: Opening slide
- End: Closing slide

#### **full**
- Uses entire screen space
- No margins or padding

#### **none**
- No built-in styling
- Complete customization freedom

---

## Components Reference

### Navigation & Structure

#### **Toc** - Table of Contents
```markdown
<Toc minDepth="1" maxDepth="2" columns="2" />
```
Props:
- `minDepth`: Minimum heading level (default: 1)
- `maxDepth`: Maximum heading level (default: Infinity)
- `columns`: Number of columns (default: 1)
- `mode`: 'all' | 'onlyCurrentTree' | 'onlySiblings'

#### **Link** - Internal Navigation  
```markdown
<Link to="42">Go to slide 42</Link>
<Link to="solutions" title="Go to solutions"/>
```

#### **SlideCurrentNo** / **SlidesTotal**
```markdown
Slide <SlideCurrentNo /> of <SlidesTotal />
```

### Media Components

#### **Tweet**
```markdown
<Tweet id="1234567890" scale="0.8" />
```

#### **Youtube**
```markdown  
<Youtube id="video_id" width="600" height="400" />
<!-- Start at specific time -->
<Youtube id="video_id?start=120" />
```

#### **SlidevVideo**
```markdown
<SlidevVideo v-click autoplay controls>
  <source src="/movie.mp4" type="video/mp4" />
  <source src="/movie.webm" type="video/webm" />
</SlidevVideo>
```
Props:
- `autoplay`: true | 'once' | false
- `controls`: Show video controls
- `autoreset`: 'slide' | 'click'
- `poster`: Thumbnail image
- `timestamp`: Start time in seconds

### Interactive Elements

#### **Arrow** / **VDragArrow**
```markdown
<Arrow x1="10" y1="20" x2="100" y2="200" color="red" width="3" />
<VDragArrow two-way />
```

#### **Transform**
```markdown
<Transform :scale="0.5" origin="center">
  <YourComponent />
</Transform>
```

#### **AutoFitText** (Experimental)
```markdown
<AutoFitText :max="200" :min="100" modelValue="Auto-sized text"/>
```

### Conditional Rendering

#### **RenderWhen**
```markdown
<RenderWhen context="presenter">
  Only visible in presenter mode
</RenderWhen>

<RenderWhen context="['slide', 'print']">
  Visible in slides and when printing
</RenderWhen>
```
Contexts: 'main' | 'visible' | 'print' | 'slide' | 'overview' | 'presenter' | 'previewNext'

#### **LightOrDark**
```markdown
<LightOrDark>
  <template #dark>Dark theme content</template>
  <template #light>Light theme content</template>
</LightOrDark>
```

---

## Code Features

### Basic Syntax Highlighting
```markdown
```js
console.log('Hello, Slidev!')
```
```

### Line Highlighting
```markdown
```ts {2,4-6|all}
function hello() {
  console.log('line 2 highlighted first')
  const x = 1
  const y = 2  // lines 4-6 highlighted second
  const z = 3
  return x + y + z
}
```
```

### Line Numbers
```markdown
```ts {lines:true}
// Line numbers enabled
function example() {
  return true
}
```
```

### Monaco Editor
```markdown
```ts {monaco}
// Interactive editor
let count = 1
count++
```

```ts {monaco-run}
// Executable editor
console.log('This runs in the slide!')
```
```

### TwoSlash TypeScript
```markdown
```ts twoslash
interface User {
  name: string
}
//      ^?
```
```

### Shiki Magic Move
````markdown
```md magic-move
```js
let count = 1
```

```js
let count = 1
count++
```

```js  
let count = 1
count++
console.log(count)
```
````

### External Code Import
```markdown
<!-- Import entire file -->
<<< @/snippets/example.ts

<!-- Import specific lines -->
<<< @/snippets/example.ts#L10-L20

<!-- Import marked region -->  
<<< @/snippets/example.ts#region-name
```

### Code Groups
````markdown
```group
```bash [npm]
npm install slidev
```

```bash [pnpm]
pnpm add slidev
```

```bash [yarn]
yarn add slidev
```
````

---

## Animation System

### Click Animations

#### **v-click**
```markdown
<div v-click>Shows on first click</div>
<div v-click>Shows on second click</div>
```

#### **v-after**
```markdown
<div v-click>First item</div>
<div v-after>Appears after first item</div>
```

#### **v-click with numbers**
```markdown
<div v-click="1">First (click 1)</div>
<div v-click="3">Third (click 3)</div>
<div v-click="2">Second (click 2)</div>
```

#### **VClick Component**
```markdown
<VClick>Content with click animation</VClick>
<VClick :at="3">Shows at click 3</VClick>
```

### Motion Animations

#### **v-motion**
```markdown
<div
  v-motion
  :initial="{ x: -80, opacity: 0 }"
  :enter="{ x: 0, opacity: 1 }"
  :click-1="{ x: 80, rotate: 180 }"
>
  Animated element
</div>
```

#### **VSwitch**
```markdown
<VSwitch>
  <template #0>First slide content</template>
  <template #1>Second slide content</template>
  <template #2>Third slide content</template>
</VSwitch>
```

### Slide Transitions
```markdown
---
transition: slide-left
---

# Slide with left transition

---
transition: fade
---

# Slide with fade transition
```

Available transitions:
- `slide-left`, `slide-right`, `slide-up`, `slide-down`
- `fade`, `fade-out`
- `zoom`, `zoom-left`, `zoom-right`
- `none` (no transition)

---

## Themes and Styling

### Theme Selection
```markdown
---
theme: default    # Clean, minimal
theme: seriph     # Elegant, serif fonts  
theme: apple-basic # Apple-style
theme: bricks     # Brick pattern
theme: purplin    # Purple gradient
---
```

### Global Styling with UnoCSS
```markdown
---
class: text-center bg-blue-500
---

# Slide with global classes

<div class="text-red-500 font-bold text-2xl">
  Styled content with UnoCSS
</div>
```

### Scoped Slide Styles
```markdown
# My Slide

<style>
h1 {
  color: red;
  font-size: 3rem;
}
</style>
```

### Custom CSS Variables
```markdown
---
style: |
  :root {
    --slidev-theme-primary: #ff6b6b;
  }
---
```

### Fonts Configuration
In `slides.md` headmatter:
```markdown
---
fonts:
  sans: 'Inter'
  serif: 'Playfair Display'  
  mono: 'JetBrains Mono'
---
```

---

## Deployment and Export

### Static Build
```bash
# Build static site
npm run build
# Output in dist/

# Preview locally
npm run preview
```

### Export Options
```bash
# Export to PDF
slidev export slides.pdf

# Export to PPTX  
slidev export slides.pptx

# Export to PNGs
slidev export slides.png

# Export with custom options
slidev export --format pdf --timeout 30000
```

### Hosting Platforms

#### **Netlify**
```toml
# netlify.toml
[build]
  publish = "dist"  
  command = "npm run build"

[build.environment]
  NODE_VERSION = "18"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### **Vercel**
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ],
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}
```

#### **GitHub Pages**
```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## Best Practices

### Content Organization
1. **Use modular imports** for better maintainability
2. **Number slide files** with prefixes: `01-`, `02-`, etc.
3. **Group related content** in logical file modules
4. **Keep slides focused** - one main idea per slide
5. **Use consistent naming** for files and components

### Performance Optimization
1. **Optimize images** - compress and use appropriate formats
2. **Lazy load content** - use v-click for progressive disclosure
3. **Minimize external dependencies** 
4. **Test on target devices** before presentation
5. **Use local assets** when possible for offline reliability

### Accessibility
1. **Provide alt text** for images
2. **Use sufficient color contrast**
3. **Include presenter notes** for screen readers
4. **Test with keyboard navigation**
5. **Consider font sizes** for readability

### Presenter Tips
1. **Practice with dev server** - test all interactions
2. **Prepare backup exports** (PDF/PPTX) 
3. **Test on presentation hardware**
4. **Use presenter mode** with notes
5. **Have contingency slides** for Q&A

---

## Troubleshooting

### Common Issues

#### **Slides not loading**
- Check file paths in imports
- Verify Node.js version >= 18
- Clear cache: `rm -rf node_modules .slidev`

#### **Images not displaying**
- Place in `public/` directory
- Use absolute paths: `/image.jpg`
- Check file extensions and formats

#### **Code highlighting not working**
- Verify language name in code blocks
- Check Shiki language support
- Ensure proper backtick formatting

#### **Animations not smooth**
- Reduce number of animated elements
- Use CSS transforms instead of changing layout properties
- Test browser performance

#### **Export failures**
- Install required dependencies for export format
- Check file permissions in output directory
- Verify sufficient disk space
- Use `--timeout` option for large presentations

#### **Theme issues**
- Check theme compatibility with Slidev version
- Verify theme installation: `npm ls @slidev/theme-*`
- Clear cache and restart dev server

### Debug Mode
```bash
# Enable debug output
DEBUG=slidev* npm run dev

# Verbose logging
slidev --log debug
```

### Browser Developer Tools
1. **Inspect elements** for styling issues
2. **Check console** for JavaScript errors  
3. **Network tab** for failed resource loads
4. **Performance tab** for animation debugging

---

## Advanced Features

### Custom Components
Create in `components/` directory:
```vue
<!-- components/MyComponent.vue -->
<template>
  <div class="my-component">
    <slot />
  </div>
</template>

<style>
.my-component {
  background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
}
</style>
```

### Global Context
Access presentation state:
```vue
<script setup>
import { $slidev } from '@slidev/client'

// Current slide number
console.log($slidev.nav.currentPage)

// Go to specific slide  
$slidev.nav.go(42)
</script>
```

### Custom Layouts
Create in `layouts/` directory:
```vue
<!-- layouts/my-layout.vue -->
<template>
  <div class="my-layout">
    <header>{{ $frontmatter.title }}</header>
    <main>
      <slot />
    </main>
  </div>
</template>
```

### Addons and Plugins
```bash
# Install addons
npm install @slidev/addon-qrcode

# Use in slides
<QRCode value="https://sli.dev" />
```

---

*This manual covers Slidev's essential features for professional presentation creation. For the latest features and updates, consult the [official Slidev documentation](https://sli.dev).*