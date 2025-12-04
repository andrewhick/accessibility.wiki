**This page is a work in progress.**

This page is an attempt to give common issues from the Web Content Accessibility Guidelines (version 2.2 level AA) a severity.

WCAG 2.2 is "all or nothing" - either you pass everything, or you fail. But fewer than 1% of UK public sector websites meet this standard.

While no WCAG failure is acceptable, some WCAG issues are more severe than others. There is a vast difference between websites and apps who do not follow the basics to those who have made a genuine effort to prevent accessibility issues - yet can't fix everything immediately for practical reasons outside their control. There's also a difference between issues that are likely to block user groups from using a site, and issues that are more of an inconvenience.

The following severities reflect those often used in quality assurance and testing. Most WCAG failures at level AA are likely to be critical or severe.

1. **Critical⛔**. Anything likely to block some users from using a website or app.
2. **Severe**. Anything likely to slow users down without blocking them.
3. Medium. Anything acting as an inconvenience without significantly slowing users down.
4. _Low_. Anything with minimal user impact.

|Success criterion|Issue|Severity|
|---|---|---|
|1.1.1 Non-text content|Meaningful image has no alternative (alt) text|**Critical⛔**|
|1.1.1 Non-text content|Meaningful image has incorrect alt text|**Critical⛔**|
|1.2.1 Audio/video only|Audio-only content has no transcript|**Critical⛔**|
|1.2.1 Audio/video only|Video-only content has no transcript or audio description|**Critical⛔**|
|1.2.2 Captions (prerecorded)|There are no captions for prerecorded video with meaningful audio|**Critical⛔**|
|1.2.2 Captions (prerecorded)|There are inaccurate captions for prerecorded video with meaningful audio|**Severe**|
|1.2.3 Audio description or media alternative (pass)|There is no transcript for meaningful video content that also has meaningful audio and an audio description|Medium|
|1.2.4 Captions (live)|There are no captions for live video with meaningful audio|**Critical⛔**|
|1.2.5 Audio description|There is no audio description for meaningful video content that also has meaningful audio|**Critical⛔**|
|1.2.5 Audio description|There is inaccurate audio description for meaningful video content that also has meaningful audio|**Severe**|
|1.3.1 Info and relationships|A form field has a visual label which is not programmatically associated with the field|**Critical⛔**|
|1.3.1 Info and relationships|Headings, lists, tables and form controls are not marked up as those items|**Severe**|
|1.3.1 Info and relationships|Visually-grouped information is also grouped programmatically|Medium|
|1.3.1 Info and relationships|Important visual cues are not shown programmatically (like indicating the current page or tab)|Medium|
|1.3.1 Info and relationships (pass)|Buttons look like links, or links look like buttons|Medium|
|1.3.2 Meaningful sequence|Content is presented in an illogical order to assistive technologies|**Critical⛔**|
|1.3.3 Sensory characteristics|Instructions rely on the user perceiving sensory characteristics (like colour or visual location)|**Critical⛔**|
|1.3.4 Orientation|Content does not work in landscape or portrait mode|**Severe**|
|1.3.5 Identify input purpose|Form fields asking for common user information use the correct autocomplete attributes|Low|
|1.4.1 Use of colour|Colour is the only way to distinguish some information|**Critical⛔**|
|1.4.2 Audio control|Autoplaying audio cannot be stopped or adjusted|**Critical⛔**|
|1.4.3 Contrast|Text has a contrast ratio below the required threshold|**Severe**|
|1.4.4 Resize text|Text cannot be increased to 200% without losing content or functionality|**Severe**|
|1.4.5 Images of text|Text is embedded in images rather than being available as text|Medium|
|1.4.10 Reflow|Content or functionality is unreachable at 320 × 256 pixels|**Critical⛔**|
|1.4.10 Reflow|Content or functionality is only reachable by scrolling in two dimensions at 320 × 256 pixels|**Severe**|
|1.4.11 Non-text contrast|Meaningful user interface components and graphics have a contrast ratio below 3:1|**Severe**|
|1.4.12 Text spacing|Text cannot be spaced out to reasonable levels|Medium|
|1.4.13 Content on hover or focus|Content appearing on hover or focus cannot be dismissed without moving the hover or focus (unless it's an error or doesn't obscure other content)|**Severe**|
|1.4.13 Content on hover or focus|Content appearing on hover or focus cannot be hovered over|**Severe**|
|1.4.13 Content on hover or focus|Content appearing on hover or focus disappears while it is still needed|**Severe**|
|2.1.1 Keyboard|Functionality does not work with a keyboard|**Critical⛔**|
|2.1.2 No keyboard trap|Keyboard focus gets trapped|**Critical⛔**|
|2.1.4 Character key shortcuts|In-page keyboard shortcuts interfere with user shortcuts|**Critical⛔**|
|2.2.1 Timing adjustable|A process times out without a way to adjust or extend it|**Critical⛔**|
|2.2.2 Pause, stop, hide|Moving content cannot be stopped or hidden|**Critical⛔**|
|2.3.1 Three flashes or below threshold|Content flashes more than 3 times a second|**Critical⛔**|
|2.4.1 Bypass blocks|There is no skip link, heading or landmark structure to help users skip past repeated content|**Severe**|
|2.4.2 Page titled|Pages do not have meaningful titles|**Severe**|
|2.4.3 Focus order|Components do not receive keyboard focus in a logical order|**Severe**|
|2.4.4 Link purpose|The purpose of a link cannot be worked out from its text or immediate context|**Critical⛔**|
|2.4.5 Multiple ways|There is only one way to get to a web page that isn't part of a process|Medium|
|2.4.6 Headings and labels|Headings or labels are not descriptive|**Critical⛔**|
|2.4.7 Focus visible|Components do not have visible keyboard focus|**Severe**|
|2.4.11 Focus not obscured|Focused components are entirely hidden by other content|Medium|
|2.5.1 Pointer gestures|Functionality relies on complex pointer gestures|**Critical⛔**|
|2.5.2 Pointer cancellation|Functionality operates on the "down" even when pressed|**Severe**|
|2.5.3 Label in name|Accessible names do not include the visible label|**Severe**|
|2.5.4 Motion actuation|Functionality relies on a user or their device moving|**Critical⛔**|
|2.5.7 Dragging movements|Functionality relies on a user dragging their mouse|**Critical⛔**|
|2.5.8 Target size|Interactive components have their centres fewer than 24 pixels apart, or fewer than 12 pixels away from other components|**Severe**|
|todo|todo|todo|