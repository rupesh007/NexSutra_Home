# NexSutra corporate website

A standalone, responsive corporate website positioning NexSutra as a modular, vendor-agnostic IoT platform for ISPs. Smart camera solutions are its first product vertical, with product direction covering both ISP-branded white-label cameras and integration of compatible existing camera systems. The website describes planned capabilities conservatively and does not claim commercial readiness.

The site uses HTML, CSS, vanilla JavaScript and the supplied local NexSutra PNG logo. It has no backend service or external runtime dependencies.

## Run locally

From this directory:

```bash
python3 -m http.server 8088
```

Open [http://localhost:8088](http://localhost:8088).

## Files

- `index.html` — page content and semantic structure
- `styles.css` — responsive visual system and reduced-motion behavior
- `script.js` — mobile navigation, accessible camera deployment selector, and lightweight reveal effects
- `assets/nexsutra_logo.png` — supplied NexSutra logo used across the site
- `assets/nexsutra-global-orb.svg` — earlier site-created Global Orb interpretation, retained but no longer used

The page uses system sans-serif fonts and has no external runtime dependencies. No build step is required. The architecture diagram presents a unified platform with direct integration for new white-label cameras and gateway integration for compatible existing camera systems.

## Content accuracy

The site distinguishes laboratory demonstrations from planned product and future capabilities. Local development-lab demonstrations include signaling, control, media integration and virtual camera simulation. Physical ODM compatibility, broad legacy-camera integration, commercial availability and field validation are not claimed. Existing camera compatibility is explicitly conditional. No quantified financial projections or guaranteed commercial outcomes are stated. TechMind is described only as the initial pilot collaborator.

The contact section is intentionally a non-functional placeholder until NexSutra supplies a real contact destination.
