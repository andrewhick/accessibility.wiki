A quick accessibility checklist for anyone writing web content.

Meeting this checklist does not guarantee that your content will fully meet Web Content Accessibility Guidelines. For a fuller test, use the [WCAG decision tree](/WCAG-decision-tree).

|Theme|Detail|
|--|--|
|Content|All content is written in plain language, avoiding jargon and acronyms.|
|Zoom|All content is readable at 200% and 400% zoom without requiring horizontal scrolling.|
|Keyboard|All interactive components (such as links and buttons) can be reached using the Tab key, and you can always see where the focus is.|
|Contrast|All text and user interface components have reasonable contrast against their backgrounds. Check visually, or use a tool such as [WAVE](https://wave.webaim.org/) or [Colour Contrast Analyser](https://www.tpgi.com/color-contrast-checker/) for accurate results.|
|Links|All links can be understood from their text (for example, "View our events list" rather than "Read more").|
|Image alt text|All images have alternative text, either by:<br><br>using an alt attribute, or describing it nearby and setting `alt=""`.|
|Images of text|Text is presented as text and not embedded in images. Logos are excepted.|
|Media|Any media has alternatives for people with visual and hearing impairments, such as an audio description or captions.|
|Distractions|There's nothing that moves, flashes or auto-plays.|
|Code|All content is marked up using appropriate tags, for example:<br><br><ul><li>Headings: `<h1> <h2> <h3>...`</li></ul><br>Links: `<a href="/index.html>Home</a>`<br>Lists: `<ul>` or `<ol>` containing `<li>`<br>Tables: `<table> <tr> <th> <td>`|
|Tables|Table header cells are marked up as headers, for example with `<th>`.|
|Language and title|Pages have an appropriate title and language set in the HTML, for example<br><br>`<html lang="en">`<br>`<title>My newsletter</title>`|