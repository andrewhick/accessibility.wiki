Use this decision tree to help decide which part of the Web Content Accessibility Guidelines something fails under.

Whenever the answer is yes, continue to the next table row.

## Keyboard and zoom

|Question|Possible failures|
|--|--|
|Can all functionality be accessed by keyboard without getting trapped?|If no, it fails 2.1.2 No keyboard trap ❌|
|Can all functionality be interacted with using a keyboard?|If no, it fails 2.1.1 Keyboard ❌|
|Is the focus state visible?|If no, it fails 2.4.7 Focus visible ❌|
|Is the focus order logical?|If no, it fails 2.4.3 Focus order ❌|
|Repeat the same steps at 200% zoom, and resizing only the text to 200%.|-|
|Is everything still readable?|If no, it fails 1.4.4 Resize text ❌|
|Is everything still keyboard accessible?|If no, it fails 2.1.1 Keyboard. ❌ It is also worth spot checking with a screen reader at this stage.|
|Repeat the same steps at 400% zoom and small screen (320 x 256)|-|
|Is everything still readable without horizontal scrolling?|If no, it fails 1.4.10 Reflow ❌|
|Is everything still keyboard accessible?|If no, it fails 2.1.1 Keyboard. ❌ It is also worth spot checking with a screen reader at this stage.|
|Can repeated navigational elements be bypassed with a skip link?|If no: does the page have a logical heading or landmark structure? If not, it fails 2.4.1 Bypass blocks ❌|
|If there are forms, go to the Forms section.|-|
|The page is probably keyboard accessible and responsive to zoom.|✅|