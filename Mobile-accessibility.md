This checklist covers a suggested way to test for Web Content Accessibility Guidelines (WCAG) on mobile applications.

The information on this page assumes that
* you are already familiar with performing [WCAG checks on websites](./Accessibility-checklist)
* you are aiming to meet the public sector accessibility regulations and testing against WCAG 2.1 AA.

## WCAG mapping

WCAG 2.1 AA applies to apps as well as websites, with the exception of 7 criteria, which are excluded based on the underlying standard, EN301549.

On mobile, many guidelines need to be tested in a different way from websites and some cannot be tested at all. The following list shows how we currently test each criteria.

|WCAG|Test|
|---|---|
|1.1.1|text|



## Test order

Here is a suggested test order covering all guidelines in scope for mobile testing.

Keyboard

Link a Bluetooth keyboard
Tab through each element on the screen and spot check interactions (keyboard)
Check the usual keyboard things (keyboard traps, focus order, focus visible, on focus, on input)
Check for character key shortcuts
Look for any hover content and test it using the keyboard (content on hover or focus)

It is easier to test zoom separately. Bypass blocks are out of scope.

Screen reader and forms (detailed test only)

Turn the screen reader (VoiceOver or TalkBack) on
Swipe right through each element on the page and check that it is read correctly, in order and as the right element. (info and relationships, meaningful sequence, link purpose, headings and labels, label in name, name/role/value)
If in doubt over anything, use the rotor to check that headings, form fields and links are all correctly identified.
Check that things are pronounced correctly (language of page)
Fill in forms and check for autocomplete and error messages (identify input purpose, labels or instructions, error suggestion/identification, error prevention)
Turn the screen reader off again

Language of parts and status messages are out of scope.

Sensory

We’ve suggested to do these tests on a tablet where possible, to increase coverage. However you can still flag any sensory issues that you find on a phone.

Check the page for the usual colour, contrast, media and other sensory things (sensory characteristics, use of colour, contrast, images of text, non-text contrast, timing adjustable, pause/stop/hide, three flashes)
If there is any doubtful contrast, take a screenshot and check it later on a computer
Look for any media (audio/video only, captions, audio description, audio control)
Switch to landscape/portrait mode and look again at the page (orientation)
Spot check anything which might fail pointer gestures, pointer cancellation and motion actuation

Zoom

It is easiest to do this all in one go and possibly at the end, as you may need to close and reopen the app each time you change the text size (this happens with the NHS app).

Set the operating system’s text size to 200% text and restart the app for changes to take effect.
Look at the appearance of each page (resize text)
An embedded website may not automatically resize the text. If this happens then check that the app’s browser has a way of resizing text to 200% instead. (On an iPhone this is marked with “aA”)
Check that, at 200%, the content reflows in both portrait and landscape modes. It is not possible to test this in the same way as on desktop (reflow)

There is no obvious way to test text spacing.

Whole site

The following are exempt: multiple ways, consistent navigation, consistent identification.
