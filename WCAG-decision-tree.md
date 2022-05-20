Use this decision tree to help decide which part of the Web Content Accessibility Guidelines (at level A or AA) something fails under. A serious issue might fail on more than one success criterion.

Whenever the answer is yes, continue to the next table row ✅.
Whenever the answer is no, look at the relevant failure marked with a cross (❌) then continue testing if you can.

## Keyboard and zoom

|Question|If not|
|--|--|
|Can all functionality be accessed by keyboard without getting trapped?|❌ 2.1.2 No keyboard trap|
|Can all functionality be interacted with using a keyboard?|❌ 2.1.1 Keyboard|
|Is the focus state visible?|❌ 2.4.7 Focus visible|
|Is the focus order logical?|❌ 2.4.3 Focus order|
|Repeat the same steps at 200% zoom, and resizing only the text to 200%.|🔁|
|Is everything still readable?|❌ 1.4.4 Resize text|
|Is everything still keyboard accessible?|❌ 2.1.1 Keyboard. It is also worth spot checking with a screen reader at this stage.|
|Repeat the same steps at 400% zoom and small screen (320 x 256)|🔁|
|Is everything still readable without horizontal scrolling?|❌ 1.4.10 Reflow|
|Is everything still keyboard accessible?|❌ 2.1.1 Keyboard. It is also worth spot checking with a screen reader at this stage.|
|Can repeated navigational elements be bypassed with a skip link?|If not, does the page have a logical heading or landmark structure?<br>❌If not, it fails 2.4.1 Bypass blocks|
|If there are forms, go to the Forms section.|-|
|If all checks pass, the page is probably keyboard accessible and responsive to zoom.|✅|

## Sensory

### TODO Colour and contrast

### Media

Look at any media on the page. This can include videos, audio tracks or animated gifs.

|Question|If not|
|--|--|
|Is all visual media free from flashing?|If not, are there fewer than three flashes per second, or is the flashing minimal?<br>❌ If not, it probably fails [2.3.1 Three flashes or below threshold](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html). If in doubt, always fail this as it presents a safety risk to some users.|
|Can any autoplaying audio which lasts for longer than 3 seconds be stopped or turned down independently of the operating system?|❌ [1.4.2 Audio control](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html)|
|If the media is audio-only and prerecorded, does it have a transcript?|If not, is the media clearly marked as an alternative to text?<br>❌ If not, it fails [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media is video-only and prerecorded, does it have a transcript or equivalent audio track?|If not, is the video clearly marked as an alternative to text?<br>❌ If not, it fails [1.2.1 Audio-only and video-only (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)|
|If the media has synchronised audio and video, continue testing.|⬇|
|If the media is a live video, and doesn't fall under the UK public sector accessibility regulations, does it have captions?|❌ [1.2.4 Captions (live)](https://www.w3.org/WAI/WCAG21/Understanding/captions-live.html)|
|If the media is prerecorded, continue testing.|⬇|
|Does the media have accurate captions?|❌ [1.2.2 Captions (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html)|
|Does the media have an audio description or an alternative such as a transcript?|❌ [1.2.3 Audio description or media alternative (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html)|
|Does the media have an audio description?|❌ [1.2.5 Audio Description (prerecorded)](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-prerecorded.html)|
|If all checks pass, the media probably meets the standard|✅|

### TODO general sensory