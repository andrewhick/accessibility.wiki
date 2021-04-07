This is a work in progress checklist for detailed testing based on the following:

* [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/TR/WCAG21/) version 2.1 at levels A and AA
* Work done by the accessibility monitoring team at the Cabinet Office's Central Digital and Data Office (formerly Government Digital Service)
* Making testing as easy and effective as possible rather than following the order in WCAG.

## 1. Axe

* Run an automated Axe test. There should be no critical or serious issues.

Warning: automated tests are not a substitute for manual testing, however they help to quickly identify certain specific barriers. If unsure whether something is an issue, test it manually.

## 2. Tab

Tab through each page and spot-check interactions. Check that:

* [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html): All links and functionality are keyboard accessible.
* [2.1.2 No keyboard trap](https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap.html): There is no keyboard trap. For embedded content, such as social media feeds, a maximum of 30 tabs is reasonable.
* [2.4.1 Bypass blocks](https://www.w3.org/WAI/WCAG21/Understanding/bypass-blocks.html): "Skip to main content" links work. Alternatively, the main heading or landmark is correctly identified.
* [2.4.3 Focus order](https://www.w3.org/WAI/WCAG21/Understanding/focus-order.html): Keyboard focus order is logical. It doesn't have to exactly match the visual order.
* [2.4.7 Focus visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html): Keyboard focus is always visible.
* [3.2.1 On focus](https://www.w3.org/WAI/WCAG21/Understanding/on-focus.html): There is no change of context when focussing on an element.
* [3.2.2 On input](https://www.w3.org/WAI/WCAG21/Understanding/on-input.html): There is no change of context when interacting with a component, unless there is a warning. This test doesn't apply to links and buttons.

## 3. Zoom and reflow

Check that:

* [1.4.4 Resize text](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html): Content and functionality work at 200% zoom.
* [1.4.10 Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html): Text reflows on a 320x256 screen, so that two-dimensional scrolling is not required.
* [1.4.12 Text spacing](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html): Text is readable at 1.5x default line height and there is "reasonable" spacing around letters, words and paragraphs. Test this using a [text spacing bookmarklet](https://dylanb.github.io/bookmarklets.html).

## 4. Colour and contrast

Check that:

* [1.4.1 Use of colour](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html): Colour is not the only means of conveying information.
* [1.4.3 Contrast (minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html): Small text has a contrast ratio of at least 4.5:1 to its background. Large text has a ratio of at least 3:1.
* [1.4.11 Non-text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html): Meaningful user interface components and graphics have a contrast ratio of at least 3:1 to their background.

## 5. Title and language

The following are usually picked up by automated checkers. The page's `<title>` is usually visible in the browser tab. If unsure, check the code manually. Check that:

* [2.4.2 Page titled](https://www.w3.org/WAI/WCAG21/Understanding/page-titled.html): The page has a relevant `<title>` tag.
* [3.1.1 Language of page](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html): The page's HTML tag has a `lang` element, usually `<html lang="en">` or `cy` for Welsh.
* [3.1.2 Language of parts](https://www.w3.org/WAI/WCAG21/Understanding/language-of-parts.html): Where there is more than one language on a page, each section has its own language attribute. Check code manually if there are multiple languages.

## 6. Media

Check that alternatives are available for video and audio content as follows:

* [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html): Audio-only content has a transcript. Video-only content has a transcript or equivalent audio track. This does not apply when the media is an alternative for text, and is clearly labeled as such.
* [1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html): Prerecorded video has captions.
* [1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html): Live video has captions.
* [1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html): Prerecorded video has audio description. If this passes, then [1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html) also passes.
* [1.4.2 Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html): Autoplaying audio longer than 3 seconds can be stopped or turned down independently of the user's operating system.

## 7. Sensory

The following checks help avoid content relying on particular sensory characteristics in order to be understood, and make sure that moving or flashing content is not intrusive. Check that:

* [1.1.1 Non-text content](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html): All non-text content has a text alternative. Test this using an automated checker or a screen reader.
* [1.3.2 Meaningful sequence](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence.html): Content is read out in a logical order. Test this by turning off styles using WAVE or reading through the page with a screen reader.
* [1.3.3 Sensory characteristics](https://www.w3.org/WAI/WCAG21/Understanding/sensory-characteristics.html): Nothing relies only on shape, colour, size, visual location, orientation, or sound to convey meaning.
* [1.4.13 Content on hover or focus](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html): Hover text can be dismissed, hovered over, and kept visible until no longer needed.
* [1.4.5 Images of text](https://www.w3.org/WAI/WCAG21/Understanding/images-of-text.html): There are no images of text, except for logos or text which can be customised.
* [2.2.2 Pause, stop, hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html):	Any moving content can be paused if it moves for longer than 5 seconds.
* [2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html) Media does not flash more than 3 times per second, unless the flash is below a given threshold.

## 8. Screen reader

Read the page using a screen reader and spot check interactive elements. Forms are covered in the next section. Check that:

* [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html): Page structure is consistent both visually and non-visually. Things are what they look like - for example, things that look like links are marked up as links.
* [2.4.4 Link purpose (in context)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html): The purpose of each link is understandable out of context (for example, no "click here" links).
* [2.4.6 Headings and labels](https://www.w3.org/WAI/WCAG21/Understanding/headings-and-labels.html): Headings and labels describe their meaning correctly.
* [2.5.3 Label in name](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html): The accessible name of each link contains its visual name.
* [4.1.2 Name, role, value](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html): Interactive components have names and roles which behave as described. This is more likely to fail when a site uses custom components rather than standard HTML.
* [4.1.3 Status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html): Content changes are read in assistive technology without disrupting focus.

## 9. Forms

1.3.5	Identify Input Purpose	AA	Content specifics	9	Forms	Forms support autofill for common input purposes (linked)
3.3.1	Error Identification	A	Forms	9	Forms	Input errors are identified using text
3.3.2	Labels or Instructions	A	Forms	9	Forms	Forms come with instructions
3.3.3	Error Suggestion	AA	Forms	9	Forms	Errors come with suggestions on how to fix (unless it's a security risk)
3.3.4	Error Prevention (Legal, Financial, Data)	AA	Forms	9	Forms	When submitting legal or financial data, the user has a chance to either undo it, confirm it or have their data checked automatically
1.3.4	Orientation	AA	Mobile	10	Motion	Page is readable and usable in both portrait and landscape
2.5.1	Pointer Gestures	A	Mobile	10	Motion	Functionality does not rely on multipoint or path-based gestures
2.5.2	Pointer Cancellation	A	Mobile	10	Motion	Clicks are not triggered by the "down" click and can be cancelled, for example by moving away or pressing Esc
2.5.4	Motion Actuation	A	Mobile	10	Motion	Functionality does not rely on motion
2.4.5	Multiple Ways	AA	Whole site	11	Whole site	There is more than one way to navigate the site - for example, links and search
3.2.3	Consistent Navigation	AA	Whole site	11	Whole site	Navigation is in a consistent order TODO: check what this means
3.2.4	Consistent Identification	AA	Whole site	11	Whole site	Functionality is named consistently TODO: check if more programmatic or descriptive. More content than code?
4.1.1	Parsing	A	Easy code	12	Validation	HTML validates correctly
2.1.4	Character Key Shortcuts	A	Keyboard	13	Shortcuts	Keyboard shortcuts can be turned off, re-mapped, or only work when the component has focus
2.2.1	Timing Adjustable	A	Movement	14	Timeout	No timeouts under 20 hours (with some exceptions)

|Test|Guidelines|
|---|---|
|1. Zoom the browser to 200% and navigate through the service. Ensure the content remains readable and stays within page boundaries.|[Resize](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html)|
|2. Navigate using only a keyboard. When tabbing, check that it's obvious where the focus lies and that it's impossible to get trapped.|[Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html),<br>[No trap](https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap.html),<br>[Focus order](https://www.w3.org/WAI/WCAG21/Understanding/focus-order.html),<br>[Focus visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html)|
|3. Check that there are no disorienting changes (such as popups or a loss of keyboard focus) without prior warning. Where hover-over content appears, ensure that the content itself can be hovered over, zoomed or dismissed, and remains visible until dismissed or no longer relevant.|[Hover](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html),<br>[On focus](https://www.w3.org/WAI/WCAG21/Understanding/on-focus.html),<br>[On input](https://www.w3.org/WAI/WCAG21/Understanding/on-input.html)|
|4. Spot check pages for a "Skip to main content" link at the top (use Shift+Tab), and access it. If there is no link, check that the headings are in a logical structure.|[Bypass](https://www.w3.org/WAI/WCAG21/Understanding/bypass-blocks.html)|
|5. Check that there are different ways to move between sections of the service, unless it's a linear process.|[Multiple ways](https://www.w3.org/WAI/WCAG21/Understanding/multiple-ways.html)|

## Visual and audio

|Test|Guidelines|
|---|---|
|1. Check colour and contrast throughout. Ensure colour (such as a red colour for errors) is never the only means of conveying information, and there are no low contrast words or icons. Use WAVE, or another [contrast checker](https://contrast-checker.glitch.me/?textColour=%23000000&objectBackground=%23ffbf47&pageBackground=%23ffffff) if unsure.|[Colour](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html),<br>[Text contrast](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html),<br>[Non text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)|
|2. Ensure no essential information is conveyed solely through images, sound, video, shapes, or screen location. For example, video-only content with no transcript or text stored as images.|[Audio/video only](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html),<br>[Prerecorded captions](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html),<br>[Media alternative](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html),<br>[Live captions](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html),<br>[Audio description](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html),<br>[Sensory](https://www.w3.org/WAI/WCAG21/Understanding/sensory-characteristics.html),<br>[Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html),<br>[Images of text](https://www.w3.org/WAI/WCAG21/Understanding/images-of-text.html)|

## Content

|Test|Guidelines|
|---|---|
|1. Check for plain English, with relevant information coming first, consistent use of terms, no unnecessary abbreviations or duplicated text.|[Meaningful sequence](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence.html),<br>[Consistent navigation](https://www.w3.org/WAI/WCAG21/Understanding/consistent-navigation.html),<br>[Consistent identification](https://www.w3.org/WAI/WCAG21/Understanding/consistent-identification.html)|
|2. Check for guidance text within form labels. For example, that a password must contain a digit before a user creates it.|[Instructions](https://www.w3.org/WAI/WCAG21/Understanding/labels-or-instructions.html)|
|3. Check that text spacing can be reasonably adjusted to 1.5x line height.|[Text spacing](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html)|

## Mobile

|Test|Guidelines|
|---|---|
|1. Check pages in portrait and landscape modes. All content should be visible and the right way up, with no two-dimensional scrolling required.|[Orientation](https://www.w3.org/WAI/WCAG21/Understanding/orientation.html),<br>[Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html)|
|2. Check that you can navigate the service without relying on gestures, such as dragging, pinching or shaking a device, and that these gestures can be disabled.|[Gestures](https://www.w3.org/WAI/WCAG21/Understanding/pointer-gestures.html),<br>[Motion](https://www.w3.org/WAI/WCAG21/Understanding/motion-actuation.html)|

## Status

|Test|Guidelines|
|---|---|
|1. Leave mandatory fields blank, or enter incorrect values. Ensure that it's clear what the error is, what the user needs to do to fix it, and that there is a link to the error.|[Error identification](https://www.w3.org/WAI/WCAG21/Understanding/error-identification.html),<br>[Error suggestion](https://www.w3.org/WAI/WCAG21/Understanding/error-suggestion.html)|
|2. Where a user submits financial, legal or test information, ensure they have a chance to check and amend it before submitting it.|[Error prevention](https://www.w3.org/WAI/WCAG21/Understanding/error-prevention-legal-financial-data.html)|
|3. Where the status of an action (such as a payment) changes, ensure the user receives confirmation of this without interrupting their flow.|[Status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html)|
|4. Ensure that actions don't take place as soon as the pointer is pressed down on a button, and can be easily cancelled by moving the pointer away.|[Pointer cancellation](https://www.w3.org/WAI/WCAG21/Understanding/pointer-cancellation.html)|

## Markup

|Test|Guidelines|
|---|---|
|1. Use WAVE on each page to help check for missing markup, poor contrast and any other "red flag" issues. (Best via a Chrome or Firefox extension on an off-network laptop).|[Non-text content](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html)|
|2. Check that page (and frame) `<title>` tags match their headings rather than being generic (for example, "GOV.UK"). The title is usually visible at the top of the browser tab.|[Page title](https://www.w3.org/WAI/WCAG21/Understanding/page-titled.html)|
|3. Check that headings and lists are correctly marked up, for example subheadings in a logical order as `<h2>` and `<h3>`, or `<ul>` and `<ol>` for bullets and numbered lists.|[Information and relationships](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html)|
|4. Sample check pages for the language they're written in (for example, `<html lang="cy">` for Welsh pages). If more than one language is used on a page, check subsection headings.|[Page language](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html),<br>[Section language](https://www.w3.org/WAI/WCAG21/Understanding/language-of-parts.html)|
|5. Copy and paste the HTML source for the most complicated pages into [an HTML validator](http://validator.w3.org), and check for major errors.|[HTML parsing](https://www.w3.org/WAI/WCAG21/Understanding/parsing.html)|
|6. The service supports common fields being auto-filled in browsers, such as first name, postcode or birthday.|[Input purpose](https://www.w3.org/WAI/WCAG21/Understanding/identify-input-purpose.html)|

## Screen reader

|Test|Guidelines|
|---|---|
|1. Check that the screen reader identifies forms, headings, links and tables correctly and consistently. The names read out by the screen reader must contain the text shown on screen.|[Headings and labels](https://www.w3.org/WAI/WCAG21/Understanding/headings-and-labels.html),<br>[Label in name](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html),<br>[Name role and value](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html)|
|2. Spot check pages for unnecessary access keys, detected via the screen reader or searching the HTML for `accesskey`. Where used, ensure that they only work when that item is in focus, and can be deactivated or re-mapped.|[Shortcuts](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html)|
|3. Check that multiple links with the same text (such as "Edit") can be uniquely understood out of context a screen reader. HTML that can be used to do this is `<span class="visually-hidden">`. Avoid "click here" links as they cannot be understood out of context.|[Link context](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html)|

## Timeouts and motion

|Test|Guidelines|
|---|---|
|1. Look for any timeouts under 20 hours. The user must be warned that a timeout exists, and able to extend it.|[Timeouts](https://www.w3.org/WAI/WCAG21/Understanding/timing-adjustable.html)|
|2. Check that any automatically updating or moving content can be paused and that there is no rapidly flashing content.|[Pause](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html),<br>[Flashing](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html)|
