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
# Algorithm Description
1. Do some image pre-processing: binarise the image, invert
2. Use recursive [xy-cut algorithm](https://en.wikipedia.org/wiki/Recursive_X-Y_cut) to segment the image in blocks.
3. For each block
1. Find all connected components of pixels and their bounding boxes
1. Remove bounding completely included in larger boxes 
Make a histogram of the component heights
1. Filter out components which are bigger than some threshold
1. Create an empty graph, which will represent a page
1. Connect all the components horizontally so that left component is connected to a component immediately to the right, if nothing is to the right, no connection should be made.
1. Find all connected components in that graph, they will represent the text lines.
1. Each text line will contain connected pixel components.
1. Find bounding rectangle for each pixel component.
1. Make a histogram of the upper and lower coordinates of that rectangle.
1. Maximums of the histogram will show us the upper and lower baselines.
1. Split each line using the whitespace between symbols.
1. Produce a list of symbol rectangles.
4. Reflow can now be made using found symbol rectangles.

**References**:
* [A modified recursive X-Y cut algorithm for solving block ordering problems](https://www.researchgate.net/publication/224146123_A_modified_recursive_X-Y_cut_algorithm_for_solving_block_ordering_problems)
* [The Rectangle Enclosure and Point-Dominance Problems Revisited](https://www.researchgate.net/publication/2627388_The_Rectangle_Enclosure_and_Point-Dominance_Problems_Revisited)
