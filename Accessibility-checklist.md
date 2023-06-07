This is an unofficial test checklist for accessibility audits for [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/TR/WCAG22/) version 2.2 at levels A and AA. The changes in version 2.2 are highlighted and may change before WCAG 2.2 is published.

If you're trying to decide which criterion something should fail on then you can also try the [WCAG decision tree](./WCAG-decision-tree).

This is just one way to test WCAG - different groupings work for different people. Other checklists are linked to at the end of the page. This one exists because so far I have struggled to find a list in a practical test order, focussing on WCAG levels A and AA, and linking back to each WCAG page.

Please provide feedback via [Twitter](https://twitter.com/andrew_hick) or [Mastodon](https://mas.to/@hick).

## Test structure

1. **Keyboard and zoom**: Tab through the page and see how it behaves at different zoom levels.
2. **Automated check**: Use an automated checker to pick up automatically-detectable issues.
3. **Sensory**: Check that things don't rely on using a particular sensory characteristic (such as audio or colour), and are not distracting.
4. **Screen reader and forms**: Detect and interact with elements such as headings, links, form controls and tables, using a screen reader.
5. **Tools**: Use the web inspector and tools to test specific things such as spacing and keyboard shortcuts.
6. **Mobile and motion**: Use a mobile device to test orientation and any gesture-dependent functionality.
7. **Whole site**: Look for consistency across the site and ensure logins are accessible.

## 1. Keyboard and zoom

### Keyboard

Tab through each page and spot-check interactive components. Check that:

* [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html): All links and functionality are keyboard accessible.
* [2.1.2 No keyboard trap](https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap.html): There is no keyboard trap. All interactive functionality (such as menus or date pickers) can be exited using the keyboard.
* [2.4.1 Bypass blocks](https://www.w3.org/WAI/WCAG21/Understanding/bypass-blocks.html): "Skip to main content" links work. Alternatively, the main heading or landmark is correctly identified.
* [2.4.3 Focus order](https://www.w3.org/WAI/WCAG21/Understanding/focus-order.html): Keyboard focus order is logical. It doesn't have to exactly match the visual order but must not be confusing.
* [2.4.7 Focus visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html): Keyboard focus is always visible.
* [2.4.11 Focus not obscured (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html): Components are not entirely hidden when they receive keyboard focus.
* [3.2.1 On focus](https://www.w3.org/WAI/WCAG21/Understanding/on-focus.html): There is no change of context when focussing on an element.
* [3.2.2 On input](https://www.w3.org/WAI/WCAG21/Understanding/on-input.html): There is no change of context when interacting with a component, unless there is a warning. This test doesn't apply to links and buttons.

### Zoom

Check that the site is readable when applying zoom settings, spot checking keyboard functionality again at higher levels of zoom.

* [1.4.4 Resize text](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html): Content and functionality work at 200% zoom.
* [1.4.10 Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html): Text reflows at 400% zoom on a 1280 pixel-wide screen, so that two-dimensional scrolling is not required.

## 2. Automated check

* Run an automated test using [Axe](https://www.deque.com/axe/) or [WAVE](https://wave.webaim.org/). There should be no critical or serious issues.

Warning: automated tests are not a substitute for manual testing, however they help to quickly identify certain specific barriers. If unsure whether something is an issue, test it manually.

## 3. Sensory

### Colour and contrast

Check there are no barriers relating to colour and contrast:

* [1.4.1 Use of colour](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html): Colour is not the only means of conveying information.
* [1.4.3 Contrast (minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html): Small text has a contrast ratio of at least 4.5:1 to its background. Large text has a ratio of at least 3:1.
* [1.4.11 Non-text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html): Meaningful user interface components and graphics have a contrast ratio of at least 3:1 to their background.

### Media

If there is audio or video content, check that alternatives are available as follows:

* [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html): Audio-only content has a transcript. Video-only content has a transcript or equivalent audio track. This does not apply when the media is an alternative for text, and is clearly labelled as such.
* [1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html): Prerecorded video has captions.
* [1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html): Live video has captions. This guideline is exempt from the UK public sector accessibility regulations.
* [1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html): Prerecorded video has audio description. If this is true, then [1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html) is also met.
* [1.4.2 Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html): Autoplaying audio longer than 3 seconds can be stopped or turned down, independently of the user's operating system.

### Other sensory checks

The following checks help avoid content relying on particular sensory characteristics in order to be understood, and make sure that moving or flashing content is not intrusive. Check that:

* [1.1.1 Non-text content](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html): All non-text content has a text alternative. Test this using an automated checker or a screen reader.
* [1.3.3 Sensory characteristics](https://www.w3.org/WAI/WCAG21/Understanding/sensory-characteristics.html): Nothing relies only on shape, colour, size, visual location, orientation, or sound to convey meaning.
* [1.4.13 Content on hover or focus](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html): Hover text can be dismissed, hovered over, and kept visible until no longer needed.
* [1.4.5 Images of text](https://www.w3.org/WAI/WCAG21/Understanding/images-of-text.html): There are no images of text, except for logos or text which can be customised.
* [2.2.1 Timing adjustable](https://www.w3.org/WAI/WCAG21/Understanding/timing-adjustable.html): Meaningful content does not have a time limit under 20 hours, unless it's essential, can be turned off, extended (with warning) or adjusted beforehand.
* [2.2.2 Pause, stop, hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html):	Any moving content can be paused if it moves for longer than 5 seconds.
* [2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html) Media does not flash more than 3 times per second, unless the flash is below a given threshold.

## 4. Screen reader and forms

Use a screen reader such as [NVDA](https://www.nvaccess.org/) or [VoiceOver](https://www.apple.com/accessibility/) to interact with the page. NVDA is free (donations requested) for Windows. VoiceOver is built into Apple devices.

### Elements

Read the page using a screen reader and spot check interactive elements. Check that:

* [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html): Page structure is consistent both visually and non-visually. For example, things that look visually like links are presented as links using a screen reader, and not as buttons.
* [2.4.4 Link purpose (in context)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html): The purpose of each link is understandable from its own text, or immediate context (for example, a "click here" or "read more" link in a separate paragraph would fail).
* [2.4.6 Headings and labels](https://www.w3.org/WAI/WCAG21/Understanding/headings-and-labels.html): Headings and labels describe their meaning correctly.
* [2.5.3 Label in name](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html): The accessible name of each user interface component includes its visual name.
* [4.1.2 Name, role, value](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html): Interactive components have names and roles which behave as described. This is more likely to fail when a site uses custom components rather than standard HTML.
* [4.1.3 Status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html): Content changes are read in assistive technology without disrupting focus.

### Forms

Fill in forms through the site and generating errors throughout - for example by leaving mandatory fields blank or entering invalid data. Check that:

* [1.3.5 Identify input purpose](https://www.w3.org/WAI/WCAG21/Understanding/identify-input-purpose.html): Forms support autofill for [common input purposes](https://www.w3.org/TR/WCAG21/#input-purposes).
* [3.3.1 Error identification](https://www.w3.org/WAI/WCAG21/Understanding/error-identification.html): Input errors are identified using text.
* [3.3.2 Labels or instructions](https://www.w3.org/WAI/WCAG21/Understanding/labels-or-instructions.html): Forms come with instructions.
* [3.3.3 Error suggestion](https://www.w3.org/WAI/WCAG21/Understanding/error-suggestion.html): Errors come with suggestions on how to fix, unless it's a security risk to do so.
* [3.3.4 Error prevention (legal, financial, data)](https://www.w3.org/WAI/WCAG21/Understanding/error-prevention-legal-financial-data.html): When submitting legal or financial data, the user has a chance to either undo it, confirm it or have their data checked automatically.
* [3.3.7 Redundant entry (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry): Users do not need to re-enter the same information within the same process, unless it's essential.

## 5. Tools

Use the browser's developer tools as well as bookmarklets to check specific criteria.

### Title and language

The page and its sections must have a correct title and language. Use the browser's developer tools and check that:

* [2.4.2 Page titled](https://www.w3.org/WAI/WCAG21/Understanding/page-titled.html): The page has a relevant `<title>` tag. This is usually visible in the browser tab. If unsure, check the code manually.
* [3.1.1 Language of page](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html): The page's HTML tag has a `lang` element, usually `<html lang="en">` for English or `cy` for Welsh.
* [3.1.2 Language of parts](https://www.w3.org/WAI/WCAG21/Understanding/language-of-parts.html): Where there is more than one language on a page, each section has its own language attribute. Check code manually if there are multiple languages.

### Reading sequence

* [1.3.2 Meaningful sequence](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence.html): Content is read out in a logical order. Test this by turning off styles using WAVE or reading through the page with a screen reader.

### Bookmarklets

Bookmarklets allow you to run a script on your page to test against specific criteria. Run the following checks:

* [1.4.12 Text spacing](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html): Text is readable at 1.5x default line height and there is reasonable spacing around letters, words and paragraphs. Test this using a [text spacing bookmarklet](https://dylanb.github.io/bookmarklets.html).
* [2.1.4 Character key shortcuts](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html): Keyboard shortcuts can be turned off, re-mapped, or only work when the component has focus. Spot check pages using a [character key shortcut bookmarklet](http://3needs.org/en/testing/code/kb-shortcuts.html).
* [2.5.8 Target size (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html): Interactive elements (such as links and buttons), plus their spacing, are at least 24 pixels across. One way to check this is with a [24 x 24 pixel cursor bookmarklet](https://adrianroselli.com/2022/05/24x24-pixel-cursor-bookmarklet.html).
* [4.1.1 Parsing (to be deprecated in WCAG 2.2)](https://www.w3.org/WAI/WCAG21/Understanding/parsing.html): HTML validates correctly using [validator tools](https://validator.w3.org/nu/about.html#extras).

## 6. Mobile and motion

Test the site using a mobile device. Check that:

* [1.3.4 Orientation](https://www.w3.org/WAI/WCAG21/Understanding/orientation.html): Each page is readable and usable in both portrait and landscape mode.
* [2.5.1 Pointer gestures](https://www.w3.org/WAI/WCAG21/Understanding/pointer-gestures.html): Functionality does not rely on multipoint or path-based gestures.
* [2.5.2 Pointer cancellation](https://www.w3.org/WAI/WCAG21/Understanding/pointer-cancellation.html): Actions are not triggered by the "down" event and can be cancelled, for example by moving away after pressing a button.
* [2.5.4 Motion actuation](https://www.w3.org/WAI/WCAG21/Understanding/motion-actuation.html): Functionality does not rely on motion.
* [2.5.7 Dragging movements (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements): Functionality does not rely on dragging.

## 7. Whole site

* [2.4.5 Multiple ways](https://www.w3.org/WAI/WCAG21/Understanding/multiple-ways.html): There is more than one way to navigate the site - for example, links and search.
* [3.2.3 Consistent navigation](https://www.w3.org/WAI/WCAG21/Understanding/consistent-navigation.html): Navigation is laid out in a consistent order across the site.
* [3.2.4 Consistent identification](https://www.w3.org/WAI/WCAG21/Understanding/consistent-identification.html): Functionality has consistent accessible names across the site. The previous screen reader tests should provide an idea of this.
* [3.2.6 Consistent help (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help): If help mechanisms exist, they appear in the same relative place on each page.
* [3.3.8 Accessible authentication (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication): Logging in does not rely on a cognitive test, such as remembering or transcribing information, or solving a puzzle.

## Other checklists

* [GOV.UK: Getting a basic check done if you can't do a detailed one](https://www.gov.uk/government/publications/doing-a-basic-accessibility-check-if-you-cant-do-a-detailed-one/doing-a-basic-accessibility-check-if-you-cant-do-a-detailed-one) - a non-exhaustive, plain English set of tests.
* [WCAG Primer](https://alphagov.github.io/wcag-primer/checklist.html#checklist) - all tests in WCAG order.
* [WebAIM](https://webaim.org/standards/wcag/checklist) - including AAA-level tests.
* [WebAxe](https://www.webaxe.org/wcag-cheat-sheets/) - a useful list of checklists all covering slightly different perspectives.