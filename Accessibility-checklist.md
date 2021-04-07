This is a work in progress checklist for detailed testing based on the following:

* [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/glance/) version 2.1 at levels A and AA
* The tests are based on work done by the accessibility monitoring team at the Cabinet Office's Central Digital and Data Office (formerly Government Digital Service)
* It covers the tests which are likely to find the most important issues first, focussing on making testing as easy as possible rather than following the order in WCAG.

## 1. Axe

1. Run an automated Axe test. There should be no critical or serious issues. Test manually if unsure.

Warning: automated tests are not a substitute for manual testing, however they help to quickly identify certain specific barriers.

## 2. Tab (work in progress)

Tab through each page and spot-check interactions. Check that:

1. [2.1.1 Keyboard (A)](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html): All links and functionality are keyboard accessible	

2.1.2	No Keyboard Trap	A	37	Tools	Navigation	Keyboard	2	Tab	There is no keyboard trap	Maximum 30 tabs for embedded content, e.g. Twitter feeds
2.4.1	Bypass Blocks	A	16	Code	Navigation	Easy code	2	Tab	Skiplinks work, or if not, h1 / main is correct	
2.4.3	Focus Order	A	38	Tools	Navigation	Keyboard	2	Tab	Keyboard focus order is logical	Doesn't have to exactly match visual order
2.4.7	Focus Visible	AA	39	Tools	Navigation	Keyboard	2	Tab	Keyboard focus is always visible	
3.2.1	On Focus	A	40	Tools	Navigation	Keyboard	2	Tab	No change of context when focussing on an element	Tab through page and spot-check interactions
3.2.2	On Input	A	41	Tools	Navigation	Keyboard	2	Tab	No change of context when interacting with a component, unless warned. This doesn't include links and buttons.	Tab through page and spot-check interactions (e.g. checkboxes, radio buttons)
1.4.4	Resize text	AA	48	Tools	Navigation	Text customisation	3	Zoom and reflow	Content and functionality works at 200% zoom	Document suggests 2 tests: zoom whole window and increase text size
1.4.10	Reflow	AA	49	Tools	Mobile	Text customisation	3	Zoom and reflow	Text reflows on a 320x256 screen	Document suggests 2 tests: 400% and small screen, suggest only doing small screen is fine for detailed testing
1.4.12	Text Spacing	AA	50	Tools	Content X	Text customisation	3	Zoom and reflow	Text is readable at 1.5x default line height and there is "reasonable" spacing around letters, words and paragraphs	Use bookmarklet (which one?)
1.4.1	Use of Color	A	12	Look & Sound	Look & Sound	Colours	4	Colour and contrast	Colour is not the only means of conveying information	
1.4.3	Contrast (Minimum)	AA	13	Look & Sound	Look & Sound	Colours	4	Colour and contrast	"Body text is at least 4.5:1
Large text is at least 3:1"	unless it's decorative or a logo
1.4.11	Non-text Contrast	AA	14	Look & Sound	Look & Sound	Colours	4	Colour and contrast	Meaningful UI components and graphics are at least 3:1	
2.4.2	Page Titled	A	28	Content	Code	Whole page	5	Title and language	The page has a relevant <title> tag	Test with Axe or WAVE
3.1.1	Language of Page	A	24	Content	Code	Content specifics	5	Title and language	The page's HTML tag has a 'lang' element, usually <html lang="en"> (or "cy" for Welsh)	Test with Axe or WAVE
3.1.2	Language of Parts	AA	25	Content	Code	Whole page	5	Title and language	Where there is more than one language on a page, each section has its own language attribute	Test with Axe. Check code manually if there are multiple languages. Unlikely to see this very often.
1.2.1	Audio-only and Video-only (Prerecorded)	A	3	Look & Sound	Look & Sound	Media	6	Media	There are transcripts (or an audio track if video only)	
1.2.2	Captions (Prerecorded)	A	4	Look & Sound	Look & Sound	Media	6	Media	Prerecorded video has captions	
1.2.3	Audio Description or Media Alternative (Prerecorded)	A	6	Look & Sound	Look & Sound	Media	6	Media	Video has audio description or transcript (superseded by 1.2.5)	
1.2.5	Audio Description (Prerecorded)	AA	7	Look & Sound	Look & Sound	Media	6	Media	Video has audio description	
1.2.4	Captions (Live)	AA	5	Look & Sound	Look & Sound	Media	6	Media	Live video has captions	
1.4.2	Audio Control	A	8	Look & Sound	Look & Sound	Media	6	Media	Autoplay audio longer than 3s can be stopped or turned down	
1.1.1	Non-text Content	A	1	Look & Sound	Code	Media	7	Sensory	All non-text content has a text alternative	Use Axe, WAVE or VoiceOver. Also look out for background images, font icons, SVGs
1.3.2	Meaningful Sequence	A	15	Code	Content	Easy code	7	Sensory	Content is read out in a logical order when styles are turned off	Turn off styles (WAVE) and/or read with screen reader
1.3.3	Sensory Characteristics	A	26	Content	Visual and Audio	Whole page	7	Sensory	Nothing relies only on shape, color, size, visual location, orientation, or sound	
1.4.13	Content on Hover or Focus	AA	43	Tools	Navigation	Keyboard	7	Sensory	Hover text can be dismissed, hovered over, and kept visible until no longer needed	Check with keyboard and mouse
1.4.5	Images of Text	AA	2	Look & Sound	Look & Sound	Media	7	Sensory	There are no images of text (unless logo/customisable)	
2.2.2	Pause, Stop, Hide	A	10	Look & Sound	Timeouts X	Movement	7	Sensory	Motion can be paused if longer than 5s	
2.3.1	Three Flashes or Below Threshold	A	9	Look & Sound	Timeouts X	Movement	7	Sensory	Media does not flash more than 3 times per second	We need to pay for something to test this reliably
1.3.1	Info and Relationships	A	20	Code	Code	Difficult code	8	Screen reader	Page structure is consistent both visually and non-visually. Things are what they look like.	Using a screen reader, check that headings, lists, tables, links match what's presented visually
2.4.4	Link Purpose (In Context)	A	22	Content	Screen reader	Content specifics	8	Screen reader	The purpose of each link is understandable out of context (for example, no "click here" links)	
2.4.6	Headings and Labels	AA	27	Content	Screen reader	Whole page	8	Screen reader	Headings and labels describe their meaning correctly	
2.5.3	Label in Name	A	23	Content	Screen reader	Content specifics	8	Screen reader	The accessible name of each link contains the visual name	Preferably at the start
4.1.2	Name, Role, Value	A	19	Code	Screen reader	Difficult code	8	Screen reader	Interactive components have names and roles which work correctly	Using a screen reader (NVDA?), check links, forms, tabs and any other dynamic functionality
4.1.3	Status Messages	AA	18	Code	Status	Easy code	8	Screen reader	Content changes are read in assistive technology without disrupting focus	Use NVDA
1.3.5	Identify Input Purpose	AA	21	Content	Code	Content specifics	9	Forms	Forms support autofill for common input purposes (linked)	
3.3.1	Error Identification	A	30	Content	Status	Forms	9	Forms	Input errors are identified using text	
3.3.2	Labels or Instructions	A	29	Content	Content	Forms	9	Forms	Forms come with instructions	
3.3.3	Error Suggestion	AA	31	Content	Status	Forms	9	Forms	Errors come with suggestions on how to fix (unless it's a security risk)	
3.3.4	Error Prevention (Legal, Financial, Data)	AA	32	Content	Status	Forms	9	Forms	When submitting legal or financial data, the user has a chance to either undo it, confirm it or have their data checked automatically	
1.3.4	Orientation	AA	47	Tools	Mobile	Mobile	10	Motion	Page is readable and usable in both portrait and landscape	Use mobile device
2.5.1	Pointer Gestures	A	44	Tools	Mobile X	Mobile	10	Motion	Functionality does not rely on multipoint or path-based gestures	Use touchscreen and mouse
2.5.2	Pointer Cancellation	A	45	Tools	Status X	Mobile	10	Motion	Clicks are not triggered by the "down" click and can be cancelled, for example by moving away or pressing Esc	Use touchscreen and mouse
2.5.4	Motion Actuation	A	46	Tools	Mobile	Mobile	10	Motion	Functionality does not rely on motion	Use mobile device
2.4.5	Multiple Ways	AA	33	Content	Navigation	Whole site	11	Whole site	There is more than one way to navigate the site - for example, links and search	unless it's a linear process
3.2.3	Consistent Navigation	AA	34	Content	Content	Whole site	11	Whole site	Navigation is in a consistent order TODO: check what this means	
3.2.4	Consistent Identification	AA	35	Content	Content	Whole site	11	Whole site	Functionality is named consistently TODO: check if more programmatic or descriptive. More content than code?	
4.1.1	Parsing	A	17	Code	Code	Easy code	12	Validation	HTML validates correctly	Use validator bookmarklet
2.1.4	Character Key Shortcuts	A	42	Tools	Screen reader	Keyboard	13	Shortcuts	Keyboard shortcuts can be turned off, re-mapped, or only work when the component has focus	Use character key shortcut bookmarklet
2.2.1	Timing Adjustable	A	11	Look & Sound	Timeouts X	Movement	14	Timeout	No timeouts under 20 hours (with some exceptions)	unless it's essential or can be adjusted/extended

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
