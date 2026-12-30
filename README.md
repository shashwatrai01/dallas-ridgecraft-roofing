# Dallas RidgeCraft Roofing

Fictional luxury residential roofing contractor demonstration website for the **Dallas–Fort Worth Metroplex**, combining a scroll-driven Three.js 3D architectural walkthrough with a full conversion-focused roofing showcase.

## Highlights
- **Interactive 3D Walkthrough**: Scroll-driven Three.js scene (`index.html`, zero build step) featuring a North Texas residence with a standing seam metal roof, copper ridge cap, animated front door, furnished rooms, and hover-liftable DFW project spec prints.
- **Photorealistic Roofing Imagery**: 12 unique architectural sample photographs in `assets/` with a pixel-matched Before/After roof comparison slider.
- **Full Commercial Sections**: Trust ledger, 6 roofing services, featured DFW projects, why choose us, 4-step process, interactive roofing materials guide, sample testimonials carousel, schematic DFW service-area map, accessible FAQ accordions, and validated demo estimate form.

## Local Preview
Serve the folder over HTTP so ES modules load properly:

```bash
npx serve .
# or
python -m http.server 4173
```

Then open `http://localhost:4173`.

## Customization
All branding, palette tokens, services, projects, service areas, testimonials, and FAQs live inside `index.html`:
- Colors & typography: `:root` CSS variables at the top of `<style>`.
- Business copy & data: `SITE_CONFIG` inside `<script type="module">`.
- Project photos: replace files inside `assets/`.

## Demo Notice
**Dallas RidgeCraft Roofing** is a fictional demonstration brand. Credentials, reviews, contact details, and form submissions are simulated placeholders for sales presentations. Connect a real backend/CRM and arrange professional legal/security review before live client deployment.
