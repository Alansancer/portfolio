# Sancer Design — Portfolio

## Development Process

My original plan was to organize all of my assets into folders with responsive image variations for better performance on slower internet connections, then build out the HTML structure page by page—starting with `index.html`, moving on to `about.html` and `contact.html`, and finishing with the portfolio pages. Usually, I like to validate my HTML first and spend a couple of days refining the CSS afterward.

However, my timeline took an unexpected turn. After finishing my weekly assignments, I took a short break before finals—and ended up getting sick right when I planned to begin my portfolio. By the time I recovered and started on Friday, I also had to spend a full day driving to the airport in Montreal to pick up visiting family. Because of the compressed schedule and the time needed to prepare responsive images, I made the practical decision to keep a few planned portfolio pages (`illustrations.html` and `art.html`) disabled in the navigation rather than removing them completely, leaving room to expand the site later. Working back-to-back on HTML, validation, and CSS under a tight deadline was intense, though surprisingly fun in its own way.

In a previous assignment, I found Bootstrap intimidating and avoided relying on it heavily. For this portfolio, I revisited my earlier Bootstrap coursework, studied how I structured it, and finally leaned into Bootstrap 6 alongside custom CSS themes (`PaperCSS` for the Contact page and `NES.css` for the Motion Graphics and Video Editing pages) to build a cleaner, responsive layout without overloading my media queries.

---

## Challenges & How I Overcame Them

* **Large Video Files & GitHub LFS:** At first, I forgot I could embed my videos via `<iframe>` and tried uploading compressed video files directly into the repository. Even after lowering the quality, the files were too large for standard GitHub pushes and stalled my workflow. I discovered GitHub LFS, but local repository issues persisted even after troubleshooting with ChatGPT, a web design friend, and an engineer. After consulting my professor, I decided the cleanest solution under my time crunch was to start fresh with a clean repository, tackle one page at a time, and embed my videos via Vimeo `<iframe>` players instead.
* **Theme Conflicts & Carousel Layouts:** Combining Bootstrap 6 with specialized CSS libraries like `PaperCSS` and `NES.css` introduced layout quirks—such as navigation alignment shifting on the Contact page and carousel controls/indicators behaving unpredictably around embedded Vimeo videos (especially when centering a vertical `9:16` video). By scoping custom CSS rules per page and refining the HTML structure with guidance from Gemini, I resolved the conflicts while keeping each page's unique visual theme intact.
* **Issues with form submission** For the past two days I have been trying to figure out how to make the form submittable. However, I feel I have been unsucccesful. I added an extra piece of link because thats what I saw it would make the website form to be submitted. Although, it is still something I am not a hundred percent sure, since it is something we have not fully explored in class. Either way it has been a fun experience and I truly hope this does not impact my grade since it works only 50% of the time. 

---

## What I Learned

Building this portfolio taught me that I genuinely enjoy creating websites—which makes deciding what direction to take with my degree an exciting challenge! Comparing my early work from last semester with this portfolio showed me how much my HTML, CSS, responsive design, and accessibility skills have grown in just one semester. I look forward to continuing to learn and refine my front-end development skills.

---

## Assets, Frameworks & Resources

### Frameworks & CSS Libraries
* [Bootstrap 6.0.0-alpha.1](https://getbootstrap.com/) — Responsive grid, navigation drawer, and carousel components
* [PaperCSS (v1.9.2)](https://www.getpapercss.com/) — Paper-inspired styling used on `contact.html`
* [NES.css (v2.3.0)](https://nostalgic-css.github.io/NES.css/) — Retro 8-bit container styling used on `motion.html` and `video.html`
* [Animate.css (v4.1.1)](https://animate.style/) — CSS animation library

### Fonts & Services
* [Google Fonts](https://fonts.google.com/) — **Fredoka**, **Open Sans**, and **Rubik**
* [Vimeo Player API](https://developer.vimeo.com/player/sdk) — Embedded video hosting for Motion Graphics and Video Editing reels
* [FormSubmit](https://formsubmit.co/) — Contact form submission handling

### References & Tools
* Personal coursework from MTM6201 (Week 4 *Picture This* assignment, Week 10 Bootstrap assignment, and Semester 1 Midterm/Final projects)
* [MDN Web Docs](https://developer.mozilla.org/) & [Stack Overflow](https://stackoverflow.com/) — Reference for non-YouTube `<iframe>` video embedding and responsive CSS techniques
* [Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/) — `README.md` formatting
* **ChatGPT & Google Gemini** — Troubleshooting GitHub LFS issues, debugging carousel behavior, improving ARIA accessibility, and organizing CSS

### Original Media & Content
* **100% Original Work:** All copywriting, photography, illustrations, motion graphics, animations, and edited videos featured across the portfolio were created entirely by me (Alan Santiago / Sancer Design). No stock images, third-party templates, or external media assets were used.