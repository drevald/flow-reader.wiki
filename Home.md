# The Problem
The problem Flow Reader is supposed to resolve is fitting of printable page size of electronic book into device screen. Existing readers suggests two approaches for this case:
First approach is to zoom print page to squeeze it into device screen:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Zoomed.png" width="240" height="400" /><br/><br/>
Backside of this is font size which makes text hardly readable.
Second approach is to show part of the page and allow user to scroll it to view other parts:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Scrolled.png" width="240" height="400" /><br/><br/>
# Suggested Solution
Suggested solution is to recognize text glyphs and reflow them into given device screen:<br/><br/>
<img src="https://github.com/Oudun/flow-reader/blob/master/docs/Flowed.png" width="240" height="400" /><br/><br/>