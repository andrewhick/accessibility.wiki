Use this decision tree to help decide which part of the Web Content Accessibility Guidelines (at level A or AA) something fails under.

Whenever the answer is yes, continue to the next table row.
Whenever the answer is no, if might fail the success criterion marked with a cross (❌). However, continue testing if you can, as a serious issue might fail on more than one success criterion.

It is not always clear whether a success criterion fails or not, and can be subjective.
If unsure, check the linked understanding page for each criterion.

For a more detailed look at testing each success criterion, a guide is in the process of being published to help determine whether something passes or fails.

## Keyboard and zoom

|Question|If not|
|--|--|
|Can all functionality be accessed by keyboard without getting trapped? This includes 3rd party functionality as it might interfere with the rest of the page.|❌ [2.1.2 No keyboard trap](https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap.html)|
|Can all functionality be interacted with using a keyboard?|❌ [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html)|
|Is the focus state visible?|❌ [2.4.7 Focus visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html)|
|Is the focus order logical?|❌ [2.4.3 Focus order](https://www.w3.org/WAI/WCAG21/Understanding/focus-order.html)|
|Does keyboard focus stay where you expect it to stay when you focus on each element?|❌ [3.2.1 On focus](https://www.w3.org/WAI/WCAG21/Understanding/on-focus.html)|
|Does keyboard focus stay where you expect it to stay when you input something into a form?|❌ [3.2.2 On input](https://www.w3.org/WAI/WCAG21/Understanding/on-input.html)|
|Repeat the same steps at 200% zoom, and resizing only the text to 200%.|-|
|Is everything still readable?|❌ [1.4.4 Resize text](https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html)|
|Is everything still keyboard accessible?|❌ [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html). It is also worth spot checking with a screen reader at this stage.|
|Repeat the same steps at 400% zoom and small screen (320 x 256)|-|
|Is everything still readable without horizontal scrolling?|❌ [1.4.10 Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html)|
|Is everything still keyboard accessible?|❌ [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html). It is also worth spot checking with a screen reader at this stage.|
|Can repeated navigational elements be bypassed with a skip link?|If not, does the page have a logical heading or landmark structure?<br>❌ If not, it fails [2.4.1 Bypass blocks](https://www.w3.org/WAI/WCAG21/Understanding/bypass-blocks.html)|
|If there are forms, go to the Forms section.|-|
|✅ If all checks pass, the page is probably keyboard accessible and responsive to zoom.||

## Sensory

### TODO Colour and contrast

### Media

Look at any media on the page. This can include videos, audio tracks or animated gifs.

|Question|If not|
|--|--|
|Is all visual media free from flashing? This includes 3rd party content as it might interfere with the rest of the page.|If not, are there fewer than three flashes per second, or is the flashing minimal?<br>❌ If not, it probably fails [2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html). If in doubt, always fail this as it presents a safety risk to some users.|
|Can any autoplaying audio which lasts for longer than 3 seconds be stopped or turned down independently of the operating system? This includes 3rd party content as it might interfere with the rest of the page.|❌ [1.4.2 Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html)|
|Can any content that moves for longer than 5 seconds be paused or hidden? This includes 3rd party content as it might interfere with the rest of the page.|❌ [2.2.2 Pause, stop, hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html)|
|If the media is a live video, does it have captions?|If not, does it fall under the UK public sector accessibility regulations?<br>If not, it fails ❌ [1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html)|
|If the media is prerecorded, continue testing.|⏹|
|If the media is audio-only and prerecorded, does it have a transcript?|If not, is the media clearly marked as an alternative to text?<br>❌ If not, it fails [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media is video-only and prerecorded, does it have a transcript or equivalent audio track?|If not, is the video clearly marked as an alternative to text?<br>❌ If not, it fails [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media has synchronised audio and video, continue testing.|⏹|
|Does the media have accurate captions?|❌ [1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html)|
|Does the media have an audio description or an alternative such as a transcript?|❌ [1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html)|
|Does the media have an audio description?|❌ [1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html)|
|✅ If all checks pass, the media probably meets the standard.||

### TODO general sensory