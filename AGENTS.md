# Kyle Chu: Professional Portfolio Website

Personal portfolio site for ENGRC 3025 (Cornell engineering communication course).
Live at https://kych23.github.io, repo `kych23/kych23.github.io`, deployed by GitHub Pages from `main` / root.

## Stack and constraints

- HTML5 UP **Landed** template (dark theme). Plain HTML, CSS, and JavaScript. No framework, no build step.
- Keep the "Design: HTML5 UP" credit in the footer (Creative Commons Attribution license).
- Do not edit the template's `assets/css/main.css`. Put every style change in `assets/css/custom.css`, linked right after `main.css`.
- Custom scripts go in `assets/js/`. Load them after the template's scripts, just before `</body>`.
- Use bracketed placeholders like `[Your headshot]` for any content Kyle has not supplied. Never invent facts, metrics, or job details.
- Never git commit anything. I will do it at the very end

## Code style

- Write plain, readable code with short, clear comments.
- Use explicit `for` loops. Avoid clever one-liners (`.map` chains, comprehension-style tricks, destructuring shortcuts).

## Audience and purpose

- Primary audience: recruiters and hiring managers filling 2027 new-grad software engineering roles at large tech companies.
- Secondary audience: engineers reviewing code, classmates, instructor.
- Goal: show Kyle can ship production code on a real team, with a lean toward applied AI.
- Design principle: layered depth. Each page shows a scannable summary first, with details one click deeper. No separate "simple vs. interactive" modes.

## Site structure (navbar order)

Home → Experience → Beyond Work → Contact (scrolls to footer) → Résumé (button, opens `resume.html`)

**Projects is hidden for the first iteration (Kyle's decision).** The page lives in `drafts/projects.html`, which is listed in `.git/info/exclude` so it is never committed or published. To bring it back: move it to the repo root and add `<li><a href="projects.html">Projects</a></li>` after Experience in every page's navbar. Its styles are still in `custom.css`.

| File              | Built from                  | Content                                                                                               |
| ----------------- | --------------------------- | ----------------------------------------------------------------------------------------------------- |
| `index.html`      | Landed `index.html`         | Name, headline, headshot in the circular banner image, short highlights linking to Experience         |
| `experience.html` | Landed `no-sidebar.html`    | Scroll-driven career timeline (multimodal piece)                                                      |
| `drafts/projects.html` (hidden) | Landed `no-sidebar.html` | Minimal single column: Syllaparse (demo video) and Latte Link (diagram), GitHub link under each |
| `about.html`      | Landed `no-sidebar.html`    | "Beyond Work" page (label chosen over the ambiguous "About"): intro paragraph plus photo gallery (multimodal piece) |
| `resume.html`     | Landed `no-sidebar.html`    | Page name "Résumé", "Download résumé (PDF)" button at top, embedded résumé image, "Last updated" line |

Shared navbar (identical on every page; match the Résumé link's class to the demo's Sign Up button):

```html
<nav id="nav">
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="experience.html">Experience</a></li>
    <li><a href="about.html">Beyond Work</a></li>
    <li><a href="#footer">Contact</a></li>
    <li><a href="resume.html" class="button primary">Résumé</a></li>
  </ul>
</nav>
```

Each page gets its own `<title>`, e.g. "Kyle Chu | Experience".

### Résumé page (`resume.html`)

- Navbar Résumé link points to `resume.html` (same tab), still styled as the highlighted button. On `resume.html` itself, the button shows "you are here" with a white ring and darker fill.
- Download button: `<a href="resume.pdf" download="Kyle_Chu_Resume.pdf">Download résumé (PDF)</a>`.
- Embedded image: `images/resume.jpg`, rendered from page 1 of `resume.pdf`, max 850px wide, with alt text summarizing the résumé. The image links to the PDF so phone users can open a zoomable copy.
- **When `resume.pdf` changes, regenerate the image:** `qlmanage -t -s 1700 -o <tmp> resume.pdf`, then `sips -s format jpeg -s formatOptions 85 <tmp>/resume.pdf.png --out images/resume.jpg`. Update the "Last updated" line.
- Home banner keeps a direct "Résumé" download link to the PDF (with a download icon).

## The three multimodal pieces (required by the course)

1. **Experience: scroll-driven career timeline**
   - Ported from Kyle's React version, which is the source of truth for behavior and content. Files: `experience.html` (content), `assets/css/custom.css` (timeline section), `assets/js/timeline.js` (behavior).
   - Five roles, most recent first: AWS (Summer 2026), CS 4670 TA (Spring 2026), Nonlinear (Summer 2025), Pi Delta Psi (Fall 2024 - Fall 2025), iGEM (Fall 2023 - Fall 2024).
   - Layout: sticky index on the left (date + organization per role, with a progress line), vertical list of entries on the right. The index is hidden at phone width (≤736px).
   - Each entry: date, job title, organization · location, then collapsible details with "What I did" and "Impact". Locations: AWS Seattle, WA; Nonlinear Remote (San Francisco, CA); CS 4670 TA, Pi Delta Psi, and iGEM Ithaca, NY.
   - Photos on AWS (team photo), Pi Delta Psi, and iGEM. Pi Delta Psi and iGEM also have a "Visit the website" link (new tab, with screen-reader text saying so). TA and Nonlinear are text-only, full width.
   - Each entry ends with a "Personal reflection" native `<details>` toggle with a chevron.
   - Behavior:
     - Scroll reveal: entries below 60% of the viewport start collapsed and open when scrolled up to that line. Once open, they stay open.
     - Active role: the index marks the role crossing a line 25% down the viewport (max 280px) with `aria-current`, and the progress line fills to it.
     - Index links: open the target and every entry above it instantly, scroll to the target, update the URL hash, and move focus to it.
   - Progressive enhancement: all content is static HTML and every entry starts open, so the page works without JavaScript. With reduced motion there is no reveal (everything stays open), but the active role still updates.
2. **Projects: Syllaparse demo video** (page currently hidden; see Site structure)
   - Captioned demo video, visible without a click. Host on YouTube (unlisted) and embed the iframe; don't commit large video files.
   - Beside it, a "What I learned" note: many syllabi don't state dates in an extractable form; the fix is flagging missing dates for the user to confirm.
   - Syllaparse is labeled a prototype.
3. **About: photo gallery**
   - Full paragraph about Kyle's life and interests at the top.
   - CSS grid of about eight captioned photos, headshot first and larger ("demand" image), then "offer" images: AWS team, hiking at Mount Rainier with summer roommates, driving range (golf), PC build, plus open slots.
   - Every image needs real `alt` text.

## Projects page details

- **Syllaparse:** turns a course syllabus into Google Calendar events using the OpenAI API. Stack tags: OpenAI API, Google Calendar API, [framework].
- **Latte Link:** Flask backend. One-line description is still a placeholder. The architecture diagram (Client → Flask API → Database) shows directly, with a caption (no toggle).
- **First iteration is deliberately minimal (Kyle's decision):** each project is a title, one sentence, stack tags, a "Source on GitHub" link, and one captioned visual. No sidebar.

## Content rules

- AWS Just Walk Out content stays limited to what Amazon has made public, plus Kyle's skills and team culture.
- No leftover demo text: remove "Lorem", "Sign Up", placeholder `#` links, the Layouts dropdown, and `elements.html` before submission.
- Footer: email, LinkedIn, GitHub, HTML5 UP credit. Remove social icons Kyle doesn't use.

## Design principles (from course readings and lectures)

Every rule below comes from a course source, cited in brackets, so each choice can be defended in the Design Rationale Report. Source key:

- **[Krug]** Steve Krug, _Don't Make Me Think_
- **[Ball]** Ball, Sheppard & Arola, _Writer/Designer_, Ch. 1–3
- **[Weber]** Weber, _Employer Perceptions of an Engineering Student's Electronic Portfolio_
- **[IEEE]** _Integrating Professional Preparedness ePortfolios Within an Undergraduate Engineering Curriculum_ (IEEE Trans. Prof. Comm., 2024)
- **[Slides]** ENGRC 3025 lecture slides (Website Pitch, Rhetorical Literacy & Analysis, Genre Conventions, What and How)

When a rule conflicts with the Landed template's defaults, the rule wins. When a rule conflicts with an explicit spec above, the spec wins; flag the conflict to Kyle instead of silently changing it.

### 1. Rhetorical situation drives every choice

- **Design for the primary audience first, without shutting out the secondary one.** Recruiters skim for fit and evidence; engineers dig into code and architecture. Put recruiter-facing summaries on top and engineer-facing depth (GitHub links, diagrams, tech details) one click down. [Ball: primary and secondary audiences hold different values]
- **Serve one primary purpose per page, with secondary purposes underneath.** Home: orient and route. Experience: prove industry readiness. Projects: show how Kyle thinks. About: show fit. [Ball: texts have a primary purpose and secondary purposes]
- **Build credibility as the implied author.** Visitors judge Kyle's competence from the site's polish, so typos, broken layouts, and leftover template text damage his ethos directly. [Ball: implied author and credibility]
- **Respect the context.** Recruiters review many candidates quickly and often on phones. Every page must work at phone width and load fast. [Ball: context; Krug: satisficing assumes fast-loading pages]

### 2. Follow genre conventions; break them only with a reason

- **Keep the portfolio genre's expected parts:** name and photo on Home, a résumé link, experience, projects, About, contact. Visitors recognize the genre by these features. [Ball Ch. 3: genre conventions are audience expectations; Slides: Genre Conventions]
- **Use multi-page tabs, not a single long scroll.** The course states that multi-page design with tabs beats single-scroll pages and custom links. Trim Landed's long scroll-driven Home page accordingly. [Slides: Website Pitch]
- **Innovate only where it clearly helps.** The scroll-driven timeline is a deliberate break from a plain list; everything else (navbar, footer, page names, links) should look conventional. [Krug: use conventions unless you have a clearly better idea]

### 3. Home page: answer "who, what, where to start" in seconds

- **Put the Site ID ("Kyle Chu") in the top-left of every page, linking to Home.** Replace Landed's "Landed" logo text. [Krug: Site ID belongs top-left on every page]
- **Add a short welcome blurb, visible without scrolling.** Two or three sentences max on who Kyle is and what he's looking for. No mission-statement language. [Krug: terse welcome blurb; Weber: Home should give a brief bio]
- **Make the résumé and LinkedIn reachable from Home without scrolling.** [Weber: employers wanted résumé and LinkedIn easy to access on the Home page]
- **Show clear starting points.** The banner's buttons (e.g., "View experience", "Résumé") should look like entry points and use plain labels. [Krug: Home must show where to start]
- **Tease the best content.** One short highlights section (AWS and Nonlinear only, per Kyle) linking to Experience, at most four items. [Krug: Home teases the good stuff; mention only the most important features, max four]
- **Show signs of life.** Include a "Last updated" date in the footer. [Krug: even sites without regular visitors need signs they aren't abandoned]
- **Keep Home simple.** Banner + blurb + one highlights section + footer. Remove Landed's extra spotlight and icon-grid sections unless they carry real content. [Weber: keep Home simple; Krug: Home page real estate is limited]

### 4. Navigation

- **Persistent navigation on every page, same place, same look, same behavior.** [Krug: persistent navigation confirms you're still on the same site]
- **"You are here" indicator.** Mark the current page in the navbar with at least two visual distinctions (e.g., accent color + underline or bold), not color alone, plus `aria-current="page"`. [Krug: indicators are usually too subtle; use more than one visual distinction]
- **Every page has a visible page name** as its largest heading, framing the page's unique content, and it must match the navbar label that led there ("Experience" link → "Experience" heading). [Krug: page names must exist, be prominent, and match what was clicked]
- **Mindless choices.** Use plain, conventional labels (Experience, Projects, Beyond Work, Contact, Résumé). No clever names. [Krug: each click should be a mindless, unambiguous choice]
- **Pass the trunk test on every page:** a visitor dropped onto any page can name the site, the page, the major sections, and where they are. [Krug: trunk test]
- **Search is not needed** for a four-page site; skip it. [Inferred from Krug's trunk test, which notes not every item appears on every site]

### 5. Page layout and visual hierarchy

- **Clear visual hierarchy:** the more important something is, the more prominent it is (size, weight, color, white space, position). Related items look related. Nested items look nested (role title spans its details; project title spans its tags and description). [Krug: Billboard Design 101]
- **Break each page into clearly defined areas** (header/nav, page name, main content, sidebar, footer) so visitors can decide what to ignore. [Krug: clearly defined areas]
- **Make everything clickable look clickable.** Buttons look like buttons; text links are underlined or otherwise distinct from body text; non-clickable text never uses the link color. Timeline index links, reflection toggles, "Source on GitHub", and "Visit the website" all need hover and focus states. [Krug: make it obvious what's clickable]
- **Minimize noise.** Remove decorative borders, extra dividers, busy backgrounds, and anything that doesn't help the visitor. Assume an element is noise until proven otherwise. [Krug: busy-ness and background noise]
- **Write for scanning.** Short paragraphs, descriptive headings, bulleted "What I did" / "Impact" content, key terms where the eye lands. [Krug: users scan, they don't read]

### 6. Ball et al.'s design choices (emphasis, contrast, organization, alignment, proximity) and CARP

- **Emphasis:** give primary emphasis to Kyle's name and the Résumé button on Home; to the page name on every other page. Only one thing per screen should shout. [Ball: emphasis guides reading of the whole]
- **Contrast:** use one accent color for actions and active states only. Use white space generously so content stands out on Landed's dark background. Body text must pass WCAG AA contrast. [Ball: contrast and white space; Slides: CARP]
- **Repetition:** reuse the same card style, tag style, heading styles, button style, spacing, and accent color across all pages so the site reads as one system. [Slides: CARP]
- **Organization:** order content by audience priority: most recent and most relevant first (timeline is already most-recent-first). [Ball: organization supports purpose]
- **Alignment:** use a strong left alignment for body text, cards, and lists. Center only short elements (page names, buttons). Avoid long centered paragraphs, which Landed uses by default. [Ball: centered alignment makes the eye wander; strong left alignment gives the eye something to follow]
- **Proximity:** keep each caption touching its image, each tag group under its title, each "Visit the website" link inside its entry. Put more space between groups than within them. [Ball: proximity signals relationship]
- **Color:** never rely on color as the only cue (active nav item, active timeline role, links). Pair color with weight, underline, icons, or position. [Krug: color coding fails for color-blind users and many who don't notice it; Slides: color as a design choice]

### 7. Writing

- **Omit needless words.** Cut every page's text roughly in half, then cut again. [Krug's Third Law]
- **No happy talk.** No "Welcome to my website!" or "Here you'll find..." intros. Start with substance. [Krug: happy talk must die]
- **No instructions.** No "Click below to learn more" or "Scroll down to see my experience." The design should make actions self-evident. [Krug: instructions must die]
- **Write every annotation for an outsider.** Each role and project states its purpose, Kyle's role, and the result in complete sentences. No insider shorthand. [IEEE: annotations failed when they assumed audience knowledge or omitted the artifact's purpose]
- **Spell out acronyms on first use** on every page where they appear: Amazon Web Services (AWS), International Genetically Engineered Machine (iGEM), Computer Vision (CS 4670). [Weber: unclear acronyms are an employer-flagged pitfall; IEEE: undefined acronyms]
- **Use complete sentences, not fragments,** in captions and descriptions. [IEEE: first-year annotations were often fragments missing information]

### 8. Content and evidence

- **Projects need pictures and diagrams.** Employers rated the projects page among the most impactful, specifically because of photos and diagrams of the work. Every project gets at least one captioned visual (architecture diagram if no screenshot). [Weber]
- **Caption and label every visual.** [IEEE: visuals lacking labels or captions were a common weakness]
- **Feature work that shows struggle and growth.** Frame Syllaparse's date-extraction limitation as an engineering lesson, not a hidden flaw. [IEEE: students chose artifacts they were proud of because they involved overcoming hard problems]
- **Choose artifacts tied to the target field** (software engineering, applied AI) and ones that make Kyle stand apart. [IEEE: artifacts connected to the target subdiscipline and unique strengths]
- **Consolidate long documents.** Link short summaries, not full reports; keep any artifact to one or two pages. [Weber]
- **About page shows fit.** Most employers' favorite page was About Me. Keep it personal but professional. [Weber]
- **Balance personal and professional.** Extra personal content can expose a candidate to bias. Include only hobbies and photos Kyle is comfortable having a hiring manager weigh. Do not link personal social media. [Weber: "double-edged sword"; employers discouraged personal social links]
- **Photos must look professional,** especially the headshot. [Weber: images say a lot about the candidate]
- **Show teamwork evidence.** Employers look for the ability to work in teams; the AWS team photo and team-oriented "What I did" lines serve this. [Weber]

### 9. Multimodality

- **Choose each mode for its affordance and be able to say why.** Spatial for the timeline (careers unfold in sequence), visual and gestural for the gallery (fit is easier to show than tell), aural/visual for video. [Ball: modes as tools with situational strengths]
- **Make the aural mode accessible:** captions on every video, a transcript for any audio. [Ball: captions and transcripts serve deaf and hard-of-hearing audiences and anyone who prefers reading]
- **Make the visual mode accessible:** meaningful `alt` text on every informative image, empty `alt=""` on purely decorative ones. [Ball: screen readers replace the visual mode for low-vision and blind audiences]
- **Treat layout as meaning.** Navigation placement, section order, and grouping are spatial-mode choices that shape audience attitudes. [Ball: spatial mode]
- **Use the online medium fully:** hyperlinks to GitHub and live sites, embedded video, interactive elements. [Weber: take full advantage of the online medium]

### 10. Digital professionalism and consistency

- **No unfinished pages.** No "Coming soon" or "Under construction." Hide a section entirely until its content exists. [Weber: under-construction pages are a pitfall]
- **No broken links.** Check every link before Kyle commits. [Weber]
- **Consistency across résumé, LinkedIn, and site.** Same titles, dates, and wording. [Weber: coordinate all three so messaging is consistent]
- **Short, clean URL** (`kych23.github.io`) for the résumé and LinkedIn. [Weber: short URL recommended; QR code optional]
- **Résumé format note for Kyle:** `resume.pdf` is currently an image inside a PDF (no text layer: zero fonts, one image). Recruiters' keyword searches, applicant tracking systems, and screen readers cannot read it, and Weber notes employers screen with keyword searches. Recommend re-exporting it as a text-based PDF from the source document (e.g. Canva/Docs/Word "Download as PDF", not "Save image as PDF").

### 11. Goodwill and performance

- **Don't spend the visitor's goodwill.** Every moment of confusion (unclear links, hidden information, slow pages) drains patience. [Krug: reservoir of goodwill]
- **Optimize images** (resize to display size, compress) so pages load fast on phones. [Krug: satisficing depends on fast-loading pages]
- **Never hide what recruiters want** (résumé, contact, dates, titles) behind extra clicks or animations. [Krug: goodwill; Weber: easy access]

### 12. Testing and iteration

- **Run a quick usability test** with 3–4 people (teammates count). [Krug: "lost-our-lease" testing needs only three or four users]
- **"Get it" test:** show Home for a few seconds, then ask what the site is and who Kyle is.
- **Key-task test:** ask them to find the résumé, open the AWS role, read a reflection, and find a project's GitHub link, without help. Note every hesitation. [Krug: key-task testing]
- **Test, fix, test again.** Testing is iterative, and one early test beats many late ones. [Krug; Slides: Website Pitch feedback loop]
- **Get outside review** from an industry professional if possible. [Weber; IEEE]

## Accessibility and quality checklist

- Pass WebAIM WAVE on every page; fix contrast failures in `custom.css` (Landed's light-gray-on-dark text is the likely problem).
- Every interactive element is reachable and usable by keyboard, with a visible focus outline.
- Add a `prefers-reduced-motion` rule that disables Landed's scroll fade-in animations.
- Navbar collapses into a working menu at phone width, with Résumé inside.
- Click every link before each push.
- Run the trunk test on every page (Section 4) and the scanning checks in Section 5.

## Grading context

The rubric scores Social Action, Context, Design, Digital Professionalism, and Multimodality. The course's four foundational concepts are mediated social action, context, design, and identity formation. Design choices should be explainable in those terms for Kyle's Design Rationale Report.

How the design principles above map to the rubric:

| Rubric area             | Principles that serve it                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Social Action           | Clear starting points, résumé one click away, obvious clickables, mindless choices (Sections 3, 4, 5)                   |
| Context                 | Rhetorical situation, genre conventions, multi-page tabs, phone-first, outsider-friendly writing (Sections 1, 2, 7)     |
| Design                  | Visual hierarchy, Ball's five design choices, CARP, noise reduction (Sections 5, 6)                                     |
| Digital Professionalism | Pitfall list, consistency with résumé and LinkedIn, professional photos, personal/professional balance (Sections 8, 10) |
| Multimodality           | Modes chosen by affordance, captions, transcripts, alt text (Section 9)                                                 |
| Identity formation      | Welcome blurb, headshot, reflections, About page, demand/offer images (Sections 3, 8, 9)                                |

## Assignment context (current milestone)

- **Milestone:** submit the first iteration of the professional website, revised using teammates' feedback on the multimodal content. Most content should already be gathered and developed.
- **Hosting:** must be live on a host. GitHub Pages is the course-recommended free option, and the one this site uses. A custom domain is optional.
- **Rhetorical situation:** content and design decisions come from the writer/subject/audience model.
  - Writer + subject = **exigence** (why the site exists now).
  - Writer + audience = **purpose**.
  - Subject + audience = **genre** (a professional portfolio site).
  - All three together = the **text** (the site itself).
  - Design so each audience can quickly find the content relevant to them.
- **Questions the site should answer** (Kyle supplies the answers; don't invent them):
  - **Audience:** who is the primary audience and who is the secondary audience, and what do they want from the site?
  - **Purpose:** what professional engineering identity should the site communicate? What job, company, teammates, and office culture is Kyle aiming for, and why?
  - **Context:** major, intended career, the type of company being applied to, and the current state of the world and job market.

## Course resources

- GitHub Hosted Digital Portfolio Guide (course handout) for design and free hosting.
- Anti-example: https://sarahannsinger.com/. The course uses it to show why WordPress and free tiers of website builders look less professional.
- Template sources: Bootstrap, W3Schools, HTML5, HTML5 UP. This site uses HTML5 UP Landed.
- Accessibility testing: https://webaim.org/ (WAVE).

## Workflow

Kyle runs these himself at the end. Do not run them.

```bash
git add .
git commit -m "Describe the change"
git push
```

The live site updates a minute or two after each push.
