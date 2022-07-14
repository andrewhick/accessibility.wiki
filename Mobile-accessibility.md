This checklist covers a suggested way to test for Web Content Accessibility Guidelines (WCAG) on mobile applications. **It is unofficial and a work in progress.**

The information on this page is written for the UK public sector accessibility regulations and assumes that
* you are familiar with performing [WCAG checks](./Accessibility-checklist) in general
* you are testing against WCAG 2.1 AA.

## WCAG mapping

WCAG 2.1 AA applies to apps as well as websites, with the exception of 7 criteria. These are excluded based on the underlying standard, [EN 301 549](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/02.01.02_60/en_301549v020102p.pdf).

On mobile, many guidelines need to be tested in a different way from websites and some cannot be easily tested. The following list shows how we currently test each criteria.

|WCAG|Testable?|Recommendation|
|---|---|---|
|[1.1.1 Non-text content](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html)|Yes|Use a screen reader to access non-text content such as images.|
|[1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)|Yes|Similar to desktop|
|[1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html)|Yes|Similar to desktop|
|[1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html)|Yes|Similar to desktop|
|[1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html)|Exempt|Exempt from the UK public sector accessibility regulations.|
|[1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html)|Yes|Similar to desktop|
|[1.3.1 Info and relationships](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html)|Yes|Use a screen reader to check that elements are read out consistently with how they appear visually or how they function.|
|[1.3.2 Meaningful sequence](https://www.w3.org/WAI/WCAG21/Understanding/meaningful-sequence.html)|Yes|Swipe through the page with a screen reader and spot check that the order is correct.||
|[1.3.3 Sensory characteristics](https://www.w3.org/WAI/WCAG21/Understanding/sensory-characteristics.html)|Yes|Similar to desktop|
|[1.3.4 Orientation](https://www.w3.org/WAI/WCAG21/Understanding/orientation.html)|Yes|Similar to desktop|
|[1.3.5 Identify input purpose](https://www.w3.org/WAI/WCAG21/Understanding/identify-input-purpose.html)|Yes|Check that auto-complete works for common input fields.|
|[1.4.1 Use of colour](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html)|Yes|Similar to desktop|
|[1.4.2 Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html)|Yes|Similar to desktop|
|[1.4.3 Contrast (minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)|Yes|Check visually or use the [Android accessibility scanner](https://support.google.com/accessibility/android/answer/6376559?hl=en-GB&ref_topic=6376582#zippy=%2Clow-contrast). If something looks borderline, take a screen shot and test it on desktop.|
|[1.4.4 Resize text](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html)|Yes|Native and embedded web pages behave differently. Try changing the operating system text size or look for a way to increase text size directly in the app.|
|[1.4.5 Images of text](https://www.w3.org/WAI/WCAG21/Understanding/images-of-text.html)|Yes|Similar to desktop|
|[1.4.10 Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html)|Limited|For reflow in native apps, there is not usually an easy way to zoom to 400%. Check that the content and functionality works in both portrait and landscape.|
|[1.4.11 Non-text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)|Yes|Check visually or use the [Android accessibility scanner](https://support.google.com/accessibility/android/answer/6376559?hl=en-GB&ref_topic=6376582#zippy=%2Clow-contrast). If something looks borderline, take a screen shot and test it on desktop.|
|[1.4.12 Text spacing](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html)|No|There is no known way to test this on mobile.|
|[1.4.13 Content on hover or focus](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html)|Limited|Although hover is not possible on a mobile, try both tapping things which generate hover text, and testing keyboard focus on those elements.|
|[2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html)|Yes|Use an external hardware keyboard.|
|[2.1.2 No keyboard trap](https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap.html)|Yes|Use an external hardware keyboard.|
|[2.1.4 Character key shortcuts](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html)|Limited|Spot-check a few keys, for example 1 2 3 a b c q x . / #|
|[2.2.1 Timing adjustable](https://www.w3.org/WAI/WCAG21/Understanding/timing-adjustable.html)|Yes|Similar to desktop|
|[2.2.2 Pause, stop, hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html)|Yes|Similar to desktop|
|[2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html)|Yes|Similar to desktop|
|[2.4.1 Bypass blocks](https://www.w3.org/WAI/WCAG21/Understanding/bypass-blocks.html)|Exempt|Does not apply to mobile apps|
|[2.4.2 Page titled](https://www.w3.org/WAI/WCAG21/Understanding/page-titled.html)|Exempt|Does not apply to mobile apps|
|[2.4.3 Focus order](https://www.w3.org/WAI/WCAG21/Understanding/focus-order.html)|Yes|Use an external hardware keyboard.|
|[2.4.4 Link purpose (in context)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html)|Yes|Similar to desktop|
|[2.4.5 Multiple ways](https://www.w3.org/WAI/WCAG21/Understanding/multiple-ways.html)|Exempt|Does not apply to mobile apps|
|[2.4.6 Headings and labels](https://www.w3.org/WAI/WCAG21/Understanding/headings-and-labels.html)|Yes|Similar to desktop|
|[2.4.7 Focus visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html)|Yes|Use an external hardware keyboard.|
|[2.5.1 Pointer gestures](https://www.w3.org/WAI/WCAG21/Understanding/pointer-gestures.html)|Yes|Similar to desktop|
|[2.5.2 Pointer cancellation](https://www.w3.org/WAI/WCAG21/Understanding/pointer-cancellation.html)|Yes|Similar to desktop|
|[2.5.3 Label in name](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html)|Yes|Use a screen reader to compare the visual label with the programmatic label.|
|[2.5.4 Motion actuation](https://www.w3.org/WAI/WCAG21/Understanding/motion-actuation.html)|Yes|Similar to desktop|
|[3.1.1 Language of page](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html)|Limited|Ensure that your mobile’s screen reader is set to the intended language and spot check that it pronounces everything reasonably accurately.|
|[3.1.2 Language of parts](https://www.w3.org/WAI/WCAG21/Understanding/language-of-parts.html)|Exempt|Does not apply to mobile apps|
|[3.2.1 On focus](https://www.w3.org/WAI/WCAG21/Understanding/on-focus.html)|Yes|Use an external hardware keyboard.|
|[3.2.2 On input](https://www.w3.org/WAI/WCAG21/Understanding/on-input.html)|Yes|Use an external hardware keyboard.|
|[3.2.3 Consistent navigation](https://www.w3.org/WAI/WCAG21/Understanding/consistent-navigation.html)|Exempt|Does not apply to mobile apps|
|[3.2.4 Consistent identification](https://www.w3.org/WAI/WCAG21/Understanding/consistent-identification.html)|Exempt|Does not apply to mobile apps|
|[3.3.1 Error identification](https://www.w3.org/WAI/WCAG21/Understanding/error-identification.html)|Yes|Similar to desktop|
|[3.3.2 Labels or instructions](https://www.w3.org/WAI/WCAG21/Understanding/labels-or-instructions.html)|Yes|Similar to desktop|
|[3.3.3 Error suggestion](https://www.w3.org/WAI/WCAG21/Understanding/error-suggestion.html)|Yes|Similar to desktop|
|[3.3.4 Error prevention (legal, financial, data)](https://www.w3.org/WAI/WCAG21/Understanding/error-prevention-legal-financial-data.html)|Yes|Similar to desktop|
|[4.1.1 Parsing](https://www.w3.org/WAI/WCAG21/Understanding/parsing.html)|Limited|This guideline only applies to HTML content but there isn’t an obvious way to check this on a mobile. The [Android accessibility scanner](https://support.google.com/accessibility/android/faq/6376582) might pick up some failures. Testing that the site works with a screen reader is probably the best way to check that the HTML is well written.|
|[4.1.2 Name, role, value](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html)|Yes|Use a screen reader to check that elements have meaningful names, are detected as the correct elements and communicate their status correctly.|
|[4.1.3 Status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html)|Exempt|Does not apply to mobile apps|

## Test order

Here is a suggested test order covering all guidelines in scope for mobile testing.

### Keyboard

1. Link a Bluetooth keyboard
2. Tab through each element on the screen and spot check interactions (2.1.1 Keyboard)
3. Look out for keyboard issues (2.1.2 No keyboard trap, 2.4.3 Focus order, 2.4.7 Focus visible, 3.2.1 On focus, 3.2.2 On input)
4. Spot check for keyboard shortcuts (2.1.4 Character key shortcuts)
5. Look for any hover content and test it using the keyboard (1.4.13 Content on hover or focus)

Bypass blocks are out of scope.

### Screen reader and forms

1. Turn the screen reader (VoiceOver or TalkBack) on
2. Swipe right through each element on the page and check that it is read correctly, in order and as the right element. (1.3.1 Info and relationships, 1.3.2 Meaningful sequence, 2.4.4 Link purpose, 2.4.6 Headings and labels, 2.5.3 Label in name, 4.1.2 Name/role/value)
3. If in doubt over anything, use the rotor to check that headings, form fields and links are all correctly identified.
Check that things are pronounced correctly (3.1.1 Language of page)
4. Fill in forms and check for autocomplete and error messages (1.3.5 Identify input purpose, 3.3.2 Labels or instructions, 3.3.1 Error identification, 3.3.3 Error suggestion, 3.3.4 Error prevention)

Language of parts and status messages are out of scope.

### Sensory

Consider doing these tests on a tablet where possible, to increase coverage. However you can still flag any sensory issues that you find on a phone.

1. Inspect the page for colour, contrast, media and other sensory things (1.3 3 Sensory characteristics, 1.4.1 Use of colour, 1.4.3 Contrast, 1.4.5 Images of text, 1.4.11 Non-text contrast, 2.2.1 Timing adjustable, 2.2.2 Pause/stop/hide, 2.3.1 Three flashes)
2. If there is any doubtful contrast, take a screenshot and check it later on a computer
3. Look for any media (1.2.1 Audio/video only, 1.2.2 Captions, 1.2.5 Audio description, 1.4.2 Audio control)
4. Switch to landscape/portrait mode and look again at the page (1.3.4 Orientation)
5. Spot check any potential motion-related failures (2.5.1 Pointer gestures, 2.5.2 Pointer cancellation, 2.5.4 Motion actuation)

### Zoom
It is easiest to do this all in one go and possibly at the end, as you may need to close and reopen the app each time you change the text size.

1. Set the operating system’s text size to 200% text and restart the app for changes to take effect.
2. Look at the appearance of each page (1.4.4 Resize text)
3. An embedded website may not automatically resize the text. If this happens then check that the app’s browser has a way of resizing text to 200% instead. (On an iPhone this is marked with “aA”)
4. Check that, at 200%, the content reflows in both portrait and landscape modes. It is not possible to test this in the same way as on desktop (1.4.10 Reflow)

There is no obvious way to test text spacing.

### Whole site

The following are exempt: multiple ways, consistent navigation, consistent identification.