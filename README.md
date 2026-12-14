# Ajaytech HTML Foundations Website

## Project description
A six-page, small-business website for Ajaytech Integrated Systems Enterprises. It is intentionally built with semantic HTML5 only. There are no stylesheets, scripts, frameworks, inline styles, website builders or generated templates.

## Pages included
- `index.html` — home page, image figure, ordered and unordered lists, internal and fragment links.
- `about.html` — business introduction, description list and external resource.
- `services.html` — service overview and a semantic data table with caption and scoped headers.
- `blog.html` — short technology articles with fragment navigation and an external resource.
- `contact.html` — contact information, email link and external link.
- `pages/application.html` — accessible service enquiry form demonstrating child-folder and parent-folder relative paths.

## HTML features used
- HTML5 doctype, `lang`, UTF-8, viewport and description metadata.
- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`, `address`.
- Logical heading hierarchy, skip link, descriptive navigation and link labels.
- Paragraphs, `strong`, `em`, ordered and unordered lists, `dl`, `dt`, `dd`.
- Relative, parent-folder, external, email and fragment links.
- SVG image assets with descriptive alternative text, `figure` and `figcaption`.
- Table caption, `thead`, `tbody`, `th`, `scope` and `td`.
- Form labels, `fieldset`, `legend`, text/email/tel inputs, select, radio buttons, checkbox, textarea, native constraints and submit button.

## What I learned
- Semantic HTML communicates page structure and meaning to browsers and assistive technology.
- Native HTML controls provide useful keyboard interaction and built-in validation.
- Relative paths depend on the location of the current document; a page inside `pages/` needs `../` to reach root-level resources.
- Tables should represent data, not be used to lay out a page.
- Alternative text should communicate the purpose or content of an informative image.
- A static HTML form needs a server-side endpoint to process submissions; this demo has no processing endpoint. Its submit button is illustrative only. Do not enter real personal information.

## Challenges encountered
- Keeping navigation paths correct from both the root pages and the nested application page.
- Demonstrating the required HTML features while keeping the content readable and meaningful.
- Making every form control explicitly labelled and grouping related controls with fieldsets and legends.

## Resources and media licences / attributions
- The Ajaytech wordmark and workspace illustration in `images/` and `media/` are original, hand-authored SVG assets created for this project; no third-party image licence is required.
- HTML element and accessibility reference: [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML).
- Accessibility guidance: [W3C Web Accessibility Initiative](https://www.w3.org/WAI/).
- Nu HTML Checker: [https://validator.w3.org/nu/](https://validator.w3.org/nu/).
- Phishing awareness resource: [US Federal Trade Commission](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams).

## Validation and screenshot evidence
- Browser screenshots for all six pages are stored in `screenshots/`.
- The HTML files passed local checks for required document structure, internal target resolution, relative asset paths, and explicit form-label associations. The six PNGs are full-page HTML render previews, not browser-captured screenshots; browser automation was blocked in the build environment.
- **W3C Nu HTML Checker evidence is attached.** The Nu checker validates a publicly reachable URL or submitted source. 

