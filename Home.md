# The Problem
The problem Flow Reader is supposed to resolve is fitting of printable page size of electronic book into device screen. Existing readers suggests two approaches for this case:
First approach is to zoom print page to squeeze it into device screen:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Zoomed.png" width="240" height="400" /><br/><br/>
Backside of this is font size which makes text hardly readable.
Second approach is to show part of the page and allow user to scroll it to view other parts:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Scrolled.png" width="240" height="400" /><br/><br/>
# Suggested Solution
Suggested solution is to recognise text glyphs and reflow them into given device screen:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Flowed.png" width="240" height="400" /><br/><br/>
# Proposed Algorithm
1. Do some image pre-processing: binarise the image, invert, find all connected components of pixels
2. Make a histogram of the component hights
3. Filter out components which are bigger than some threshold
4. Create an empty graph
5. Connect all the components horizontally so that left component is connected to a component immediately to the right
6. Find all connected components in that graph, they will represent the text lines
7. Each line will contain pixel connected components
8. Find bounding rectangle for each pixel component
7. Make a histogram of the upper and lower coordinates of that rectangle
8. Maximums of the histogram will show us the upper and lower baselines
9. Split each line using the whitespace between words.
