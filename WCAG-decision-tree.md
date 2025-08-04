Use this decision tree to help decide which criteria of the Web Content Accessibility Guidelines (version 2.2 to level AA) something might fail under. Choose the relevant sections for the thing you are testing. Whenever the answer is yes, continue to the next table row.

Although the most wide-ranging issues appear first in each table, a serious issue might fail on more than one success criterion. This page is intended to help you find the "main" criterion to fail an issue under, to avoid duplication in an audit report. The wording is intentionally kept simple, and it can be subjective whether a success criterion fails or not. If unsure, read the linked understanding page for each criterion or try the detailed [accessibility testing guide](https://github.com/alphagov/wcag-primer/wiki).

It is also recommended to use an automated tool alongside manual testing, as this will quickly identify some issues, including some contrast failures or missing labels. However, you'll always need manual testing for full coverage.

This is unofficial. If you have any feedback, please contact me on [Bluesky](https://bsky.app/profile/andrewhick.bsky.social) or [LinkedIn](https://www.linkedin.com/in/arhick/).

These themes were also the basis for the [WCAG 2.2 map by theme](https://andrewhick.com/accessibility/wcag-map/), which groups similar criteria together by common theme.

Test groupings:

* [Keyboard](#keyboard)
* [Zoom](#zoom)
* [Sensory](#sensory)
  * [Media](#media)
  * [Colour, contrast and sensory checks](#colour-contrast-and-sensory-checks)
* [Code](#code)
  * [Title and language](#title-and-language)
  * [Labels and assistive technology support](#labels-and-assistive-technology-support)
    * [Forms](#forms)
* [Gestures](#gestures)
* [Whole site](#whole-site)

## Keyboard

If you're testing with a keyboard on a Mac then you will need to [activate keyboard navigation](https://www.a11y-collective.com/blog/how-to-activate-keyboard-navigation-on-macos/) before you start for the first time.

|Check|If not|
|--|--|
|Can all functionality be accessed by keyboard without getting trapped?<br><br>This applies to all page content, not just that in scope of your audit, as a failure could [interfere](https://www.w3.org/TR/WCAG22/#cc5) with the rest of the page.|Fail: [2.1.2 No keyboard trap](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html)|
|Can repeated navigational elements be bypassed with a skip link?|Does the page have a logical heading or landmark structure?<br><br>If not, fail: [2.4.1 Bypass blocks](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html)|
|Can all functionality be interacted with using a keyboard?|Fail: [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)|
|Are all components at least partially visible when they receive keyboard focus?|Fail: [2.4.11 Focus not obscured (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)|
|Is the focus indicator clearly visible?|If the focus state is indicated purely by a change from one colour to another, and the contrast ratio between those two colours is below 3:1, fail: [1.4.1 Use of colour](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).<br><br>If no part of the focus indicator has a contrast ratio of at least 3:1 against its surroundings, fail: [1.4.11 Non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).<br><br>If the focus indicator is invisible, fail: [2.4.7 Focus visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html).|
|Is the focus order logical?|Fail: [2.4.3 Focus order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)|
|Does keyboard focus stay where you expect it to stay when you focus on each element?|Fail: [3.2.1 On focus](https://www.w3.org/WAI/WCAG22/Understanding/on-focus.html)|
|Does keyboard focus stay where you expect it to stay when you input something into a form?|Fail: [3.2.2 On input](https://www.w3.org/WAI/WCAG22/Understanding/on-input.html)|
|Use the [bookmarklet from <span lang="de">BITV-Test Prüfverbund</span> to check for character key shortcuts (linked)](http://3needs.org/en/testing/code/kb-shortcuts.html). This only needs to be carried out at 100% zoom.|-|
|Can any keyboard shortcuts can be turned off, re-mapped, or do they only work when focussed on a particular component?|Fail: [2.1.4 Character key shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html)|

## Zoom

|Check|If not|
|--|--|
|Repeat the keyboard steps at 200% zoom.|-|
|Is everything still readable?|Fail: [1.4.4 Resize text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)|
|Is everything still keyboard accessible?|Fail: [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html). It is also worth spot checking with a screen reader at this stage.|
|Repeat the same keyboard steps at 400% zoom and on a small screen (320×256).|-|
|Is everything still readable without horizontal scrolling?|Fail: [1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)|
|Is everything still keyboard accessible?|Fail: [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html). It is also worth spot checking with a screen reader at this stage.|
|Reset the page to 100% zoom and use [Dylan Barrell's bookmarklet to change the text spacing](https://dylanb.github.io/bookmarklets.html).|-|
|Is text still readable when spaced out?|Fail: [1.4.12 Text spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html)|

## Sensory

### Media

Review any audio, playable or moving media on the page. This can include videos, carousels, audio tracks or animated gifs.

|Check|If not|
|--|--|
|Is all visual media free from flashing?<br><br>This applies to all page content, not just that in scope of your audit, as a failure could [interfere](https://www.w3.org/TR/WCAG22/#cc5) with the rest of the page.|Are there fewer than three flashes per second, or is the flashing minimal?<br><br>If not, fail: [2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html). If in doubt, always fail this as it presents a safety risk to some users.|
|Can any autoplaying audio which lasts for longer than 3 seconds be stopped or turned down independently of the operating system?<br><br>This applies to all page content, not just that in scope of your audit, as a failure could [interfere](https://www.w3.org/TR/WCAG22/#cc5) with the rest of the page.|Fail: [1.4.2 Audio control](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html)|
|Can any content that moves for longer than 5 seconds be paused or hidden?<br><br>This applies to all page content, not just that in scope of your audit, as a failure could [interfere](https://www.w3.org/TR/WCAG22/#cc5) with the rest of the page.|Fail: [2.2.2 Pause, stop, hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)|
|If the media is a live video, does it have captions?|Fail: [1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG22/Understanding/captions-live.html).<br><br>Live captions are not in scope of the UK accessibility regulations.|
|If the media is prerecorded, then continue.|Otherwise, skip the rest of this table.|
|If the media is audio-only, does it have a transcript?|Is the media clearly marked as an alternative to text?<br><br>If not, fail: [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media is video-only, does it have a transcript or equivalent audio track?|Is the video clearly marked as an alternative to text?<br><br>If not, fail: [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media has synchronised audio and video, continue testing.|Otherwise, skip the rest of this table.|
|Does the media have accurate captions?|Fail: [1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html)|
|Does the media have an audio description or an alternative such as a transcript?|Fail: [1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-or-media-alternative-prerecorded.html)|
|Does the media have an audio description?|Fail: [1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-prerecorded.html)|

### Colour, contrast and sensory checks

|Check|If not|
|--|--|
|Can all visual information be understood without relying on colour alone?|If not, and the contrast ratio between the differences in colour is below 3:1, then it fails [1.4.1 Use of colour](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).|
|Do all instructions avoid relying on sensory characteristics such as shape, colour, size, visual location, orientation or sound in order to convey meaning?|Fail: [1.3.3 Sensory characteristics](https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html)|
|Does small text (below 18pt or 14pt bold) have a contrast ratio of at least 4.5:1?|Fail: [1.4.3 Contrast (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)|
|Does large text (at least 18pt or 14pt bold) have a contrast ratio of at least 3:1?|Fail: [1.4.3 Contrast (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)|
|Do user interface elements have a contrast ratio of 3:1 against their background?|If the parts with low contrast were removed, would the elements still be understandable?<br><br>If not, fail: [1.4.11 Non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)|
|Can any content which appears when hovered over or focussed be: dismissed, hovered over, and kept visible until no longer needed?|Fail: [1.4.13 Content on hover or focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)|
|Is all meaningful content presented without a time limit?|Is the time limit either: over 20 hours, essential, able to be turned off, extendable (with a warning) or adjusted beforehand?<br><br>If not, fail: [2.2.1 Timing adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)|
|If there are images on the page then continue.|Otherwise, skip the rest of this table.|
|Do images and symbols have a text alternative?|Fail: [1.1.1 Non-text content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html).<br><br>For interactive elements, read the 'Labels and assistive technology support' section.|
|Is all meaningful text on the page available as text, rather than being embedded in an image?|Is it a logo or text which is essential to be provided in this particular way?<br><br>If not, fail: [1.4.5 Images of text](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html)|

## Code

### Title and language

|Check|If not|
|--|--|
|Does the page have a `<title>` tag which uniquely describes the page's topic or purpose?|Fail: [2.4.2 Page titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html)|
|Does the page have a default language set using `<html lang>`?|Fail: [3.1.1 Language of page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html)|
|Is each section that is in a different language from the page default marked up with the correct language?|Fail: [3.1.2 Language of parts](https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html)|

### Labels and assistive technology support

|Check|If not|
|--|--|
|Do elements that require user input have visible labels?|Fail: [3.3.2 Labels or instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html)|
|Is the purpose of each link understandable from its text or immediate context?|Fail: [2.4.4 Link purpose (in context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)|
|If there are headings or labels, are they descriptive? This refers to both visible labels and accessible names.|Fail: [2.4.6 Headings and labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html)|
|If a component has a visible text label and an accessible name, does the accessible name include the visible label?|Fail: [2.5.3 Label in name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)|
|Is content (such as headings, lists and tables) coded and structured consistently with how it appears visually?|Fail: [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)|
|Is functionality (such as links, form fields and buttons) coded consistently with how it appears visually and functions?|Fail: [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)|
|Is the accessible name, role and value (or state) of each element clear and correct when using assistive technology?|Fail: [4.1.2 Name, role, value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html).<br><br>If there is a visible label which is incorrectly associated with the field, you may wish to fail this for [1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html) instead to highlight that visible and programmatic information need to be consistent.|
|Is content read out in a logical order when using a screen reader?|Fail: [1.3.2 Meaningful sequence](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html)|

#### Forms

If there are form controls on the page (such as text fields, buttons, radio buttons and checkboxes), also check the following:

|Check|If not|
|--|--|
|Do all instructions avoid relying on shape, colour, size, visual location, orientation or sound in order to convey meaning?|Fail: [1.3.3 Sensory characteristics](https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html)|
|Do form fields have appropriate autocomplete values for [common input purposes (linked)](https://www.w3.org/TR/WCAG22/#input-purposes)? This can be tested with [Rachele DiTullio's autocomplete bookmarklet](https://racheleditullio.com/blog/2023/11/autocomplete-accessibility-bookmarklet/).|Fail: [1.3.5 Identify input purpose](https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html)|
|Does focus stay where you expect it to stay when you focus on each element?|Fail: [3.2.1 On focus](https://www.w3.org/WAI/WCAG22/Understanding/on-focus.html)|
|Does focus stay where you expect it to stay when you input something into a form?|Fail: [3.2.2 On input](https://www.w3.org/WAI/WCAG22/Understanding/on-input.html)|
|If status changes are shown without reloading the page, are those changes communicated to a screen reader user?|Fail: [4.1.3 Status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)|
|If the form can generate errors, continue.|Otherwise, skip the rest of this table.|
|Are errors highlighted using text?|Fail: [3.3.1 Error identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html)|
|Do the errors include suggestions on how to fix them?|Would it be a security risk to provide suggestions?<br><br>If not, fail: [3.3.3 Error suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)|
|Can submissions be undone, confirmed or automatically checked?|Fail: [3.3.4 Error prevention (legal, financial, data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html)|
|When information needs to be re-entered in a form, is that information either auto-populated or selectable from a list?|Fail: [3.3.7 Redundant entry (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry)|
|When logging in, is this possible without needing to remember or transcribe information, or solve a puzzle?|Fail: [3.3.8 Accessible authentication (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)|

## Gestures

Test the site using a mobile device. Check that:

|Check|If not|
|--|--|
|Is each page readable and usable in both portrait and landscape mode?|Fail: [1.3.4 Orientation](https://www.w3.org/WAI/WCAG22/Understanding/orientation.html)|
|Can functionality be used without relying on motion?|Fail: [2.5.4 Motion actuation](https://www.w3.org/WAI/WCAG22/Understanding/motion-actuation.html)|
|Can functionality be used without relying on path-based or multi-point gestures?|Fail: [2.5.1 Pointer gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html)|
|Can functionality be used without relying on dragging?|Fail: [2.5.7 Dragging movements (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements)|
|Can actions be cancelled after touching a button, for example, by dragging away?|Fail: [2.5.2 Pointer cancellation](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html)|
|Is the size of all interactive elements plus the spacing between them at least 24 pixels across?<br><br>This can be tested with [Steve Faulkner's target size bookmarklet](https://cdpn.io/pen/debug/YzdwWZw).|Fail: [2.5.8 Target size (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)|

## Whole site

Compare similar pages across the whole site and check:

|Check|If not|
|--|--|
|Is there more than one way to get to pages which aren't part of a linear process (for example, a navigation bar and search functionality)?|Fail: [2.4.5 Multiple ways](https://www.w3.org/WAI/WCAG22/Understanding/multiple-ways.html)|
|Are any repeated navigational elements laid out in a consistent order across the site?|Fail: [3.2.3 Consistent navigation](https://www.w3.org/WAI/WCAG22/Understanding/consistent-navigation.html)|
|Is similar functionality named consistently across the site (for example, consistent use of 'search' or 'find')?<br><br>This applies to both visible and accessible names.|Fail: [3.2.4 Consistent identification](https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html)|
|Do any help mechanisms appear in the same relative order on each page?|Fail: [3.2.6 Consistent help (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help)|

## AA compliance

✅ If all of the checks pass then the page is probably accessible to most users up to WCAG 2.2 levels A and AA. This is still however a minimum standard. You should test with people with disabilities to identify other issues, and gain further insight into the accessibility of your site.