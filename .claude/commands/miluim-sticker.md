# מדבקת מילואים — עסק של מילואימניק

Add an "עסק של מילואימניק" circular sticker badge to this website's hero or profile area.

## Steps

### 1. Explore the codebase
- Identify the framework: Next.js, React (Vite/CRA), Vue, Astro, SvelteKit, plain HTML, or other
- Find the main hero section or most prominent visual area near the top of the page
- Look for: profile photos, hero images, main illustrations, or a prominent header area

### 2. Determine placement

Priority order for placement anchor:
1. **Profile photo** — upper-left or upper-right corner of the photo container, offset slightly outside the circle edge
2. **Hero image or illustration** — corner of the image container
3. **No prominent image** — upper-left corner of the hero section itself

Placement rules:
- Size: **68–80px** (larger on big hero photos, smaller on compact layouts)
- Rotation: between **-12° and -6°** (counterclockwise)
- Position: slightly overlapping the edge of its anchor (e.g. `-left-4 -top-2` in Tailwind or `left: -16px; top: -8px` inline)
- For **RTL sites** (check `dir="rtl"` or `lang="he"` or `lang="ar"`): prefer **left side** placement
- Must NOT overlap: nav links, CTA buttons, headline text, or any interactive element
- The parent container must have `position: relative` — add it if missing

### 3. Ask the user about the asset

Before making any edits, ask:

> **How would you like to include the sticker image?**
>
> **Option A — CDN URL** (recommended): served from GitHub, no files added to your project.
> `https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/assets/miluim-sticker.png`
>
> **Option B — Local file**: I'll copy `miluim-sticker.png` into your project's assets folder (e.g. `public/assets/` or `public/images/`). No external dependency.

If the user chooses Option B, copy the file `assets/miluim-sticker.png` from this skill's repo into the appropriate assets directory of their project, then reference the local path.

### 4. Implement

**React / Next.js with `next/image`:**
```tsx
<div className="absolute -left-4 -top-2 w-[72px] h-[72px] rounded-full overflow-hidden shadow-lg rotate-[-8deg]">
  <Image src="ASSET" alt="עסק של מילואימניק" fill className="object-cover" />
</div>
```

**React / Next.js with plain `<img>`:**
```tsx
<img
  src="ASSET"
  alt="עסק של מילואימניק"
  className="absolute -left-4 -top-2 w-[72px] h-[72px] rounded-full object-cover shadow-lg rotate-[-8deg]"
/>
```

**Vue / Astro / plain HTML (inline styles):**
```html
<img
  src="ASSET"
  alt="עסק של מילואימניק"
  style="position:absolute;left:-16px;top:-8px;width:72px;height:72px;border-radius:50%;object-fit:cover;transform:rotate(-8deg);box-shadow:0 4px 12px rgba(0,0,0,.2)"
/>
```

Replace `ASSET` with the CDN URL or local path chosen in step 3.

### 5. Report
After editing, state:
- Which file was edited and where the sticker was anchored
- Asset source (CDN or local path)
- Any structural changes made (e.g. added `position:relative` to parent)
