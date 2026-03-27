# Passover 2026 Event Page — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-page event site for Passover 2026 in New Orleans (April 3-5) with an embedded Google Calendar and shared Google Photos album link.

**Architecture:** Static HTML/CSS/JS page, no build tools, deployed via GitHub Pages on `bhorwitz-ahd/passover-2026`.

**Tech Stack:** HTML5, CSS3, Google Fonts (Inter), Google Calendar iframe embed

---

### Task 1: Create index.html with full page

**Files:**
- Create: `index.html`

**Step 1: Write the complete page**

Create `index.html` with:
- Config section at top of `<script>` for easy editing (album link placeholder)
- Hero section: "Passover 2026", "New Orleans", "April 3-5"
- Schedule section: Google Calendar iframe embed using the user's embed code:
  ```html
  <iframe src="https://calendar.google.com/calendar/embed?src=dc1fbb7b5eb4ca9157e58fe2dd4d442cc2312302ee2143199f8245a2de36cca7%40group.calendar.google.com&ctz=America%2FChicago" style="border: 0" width="800" height="600" frameborder="0" scrolling="no"></iframe>
  ```
- Photos section: "View & Add Photos" button (link to shared Google Photos album — placeholder until Ben creates it)
- Footer
- All CSS embedded in `<style>` tag
- Responsive design (mobile-first)
- Palette: deep navy (#1a1a2e), gold (#d4a843), cream (#faf8f5), white cards
- Font: Inter from Google Fonts

**Step 2: Test locally**

Open `index.html` in browser. Verify:
- Hero renders with correct text
- Calendar embed loads and shows events
- Photos button is visible and styled
- Page looks good on mobile (resize browser)

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add Passover 2026 event page with calendar embed and photo sharing"
```

---

### Task 2: Create GitHub repo and enable Pages

**Step 1: Create remote repo**

```bash
gh repo create bhorwitz-ahd/passover-2026 --public --source=. --push
```

**Step 2: Enable GitHub Pages**

```bash
gh api repos/bhorwitz-ahd/passover-2026/pages -X POST -f "build_type=workflow" -f "source[branch]=main" -f "source[path]=/"
```

Or if that fails, enable via GitHub Settings UI.

**Step 3: Verify deployment**

Visit `https://bhorwitz-ahd.github.io/passover-2026/` and confirm the page loads.

---

### Task 3: Update config with Google Photos album link

**Step 1: Ben creates shared album and provides link**

Once Ben shares the Google Photos album URL, update the placeholder in `index.html`.

**Step 2: Commit and push**

```bash
git add index.html
git commit -m "feat: add Google Photos shared album link"
git push
```
