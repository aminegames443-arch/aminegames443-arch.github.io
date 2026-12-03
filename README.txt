HASSEN MRABET — ITECH UNIVERSITY DIGITAL PROFILE

Project
-------
Lightweight, responsive static profile for Hassen Mrabet, Directeur Général
of ITECH University, Tunisia. It uses HTML, CSS, and vanilla JavaScript; no
build step, backend, database, or third-party JavaScript is needed.

Files
-----
- index.html: profile, contact links, metadata, responsive styles, and vCard
  download behavior.
- assets/hassen-portrait.jpg: portrait supplied in the original project.
- assets/itech-logo.jpg: logo supplied in the latest client image.
- assets/itech-logo-reference.png: previous cropped logo reference, retained but
  no longer used by the page.
- assets/social-preview.png: custom navy and turquoise social-sharing graphic.

Current contact details
-----------------------
Name: Hassen Mrabet
Title: Directeur Général
Organization: ITECH University
Phone / WhatsApp: +216 28 640 000
Professional email: hassen.mrabet@itech-university.tn
University email: itechuniversite@gmail.com
Website: https://www.itech-university.tn/
Facebook: https://www.facebook.com/share/1CQ5f17obX/?mibextid=wwXIfr
Google Maps: https://maps.app.goo.gl/PpyomUHUa2eUwZLo9
Address: Ceinture Bourguiba de Gremda, vers Caid Med, Sfax, Tunisia

Preview locally
---------------
Open index.html in a modern browser, or serve this folder with any static file
server. The site is self-contained and does not need dependencies.

GitHub Pages deployment
-----------------------
The project is published from the public repository:
https://github.com/aminegames443-arch/aminegames443-arch.github.io

The free public site URL is:
https://aminegames443-arch.github.io/

The site is a static page, so it has no build or install step and needs no
environment variables or backend service. GitHub Pages serves it over HTTPS.
The public repository is required for GitHub Free Pages hosting.

Social sharing and search metadata
----------------------------------
The page title, description, canonical URL, browser theme color, and Open
Graph/Twitter preview graphic are set in index.html. The preview graphic is
1200 × 630. The logo supplied by the client is used without redesign. The
portrait is still the crop supplied with the original project; replace it only
if the client supplies an approved original portrait.

NFC setup (separate physical step)
---------------------------------
After production deployment is approved and its HTTPS URL is verified:
1. Open an NFC writing app that can write an NDEF URL record.
2. Choose URL/URI record and enter the final public HTTPS profile URL.
3. Write it to the NFC tag, then scan the card with a second phone and confirm
   that the profile opens. NFC programming has not been performed by this
   project.

Updating the profile
--------------------
- Edit the visible identity, links, address, and contact text in index.html.
- Update the vCard lines in the inline script in the same file whenever a
  contact detail changes. Keep the downloaded filename Hassen-Mrabet.vcf.
- Replace the portrait or logo only with client-approved files; keep the
  filenames above or update their src paths.
- Update the page description and sharing metadata if the public identity or
  final production URL changes.
- Redeploy and recheck the contact links and downloaded vCard after edits.

Audit and implementation notes
------------------------------
The initial V1 already included the static responsive page, direct call,
WhatsApp, both email links, university and Facebook links, a Maps search, and
JavaScript-generated vCard. The existing links and displayed contact details
match the supplied brief. Improvements in this revision include clearer
semantic landmarks and headings, a keyboard skip link and visible focus,
reduced-motion support, more consistent mobile spacing, safer external-link
attributes, a real button for contact download, and vCard UTF-8 line folding
with CRLF line endings and a properly escaped address value.

The supplied portrait and logo are crops from the physical card concept, not
original high-resolution source assets. The current crop is retained without
redesigning or generating a replacement. A branded social preview graphic is
included; its absolute public image URL and og:url must be set after the
production URL is chosen.

Verification status
-------------------
The source and contact links were checked against the supplied brief. The
vCard is emitted as UTF-8 vCard 3.0 with CRLF line endings, folded lines, and a
.vcf filename. Native contact import on iPhone and Android and real-device
responsive behavior require physical devices and must be checked separately.
