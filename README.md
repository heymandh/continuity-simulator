# Continuity simulator

Type a piecewise function and check whether it is continuous at a point. It shows the graph, both one-sided limits, f(a) and the type of discontinuity, and gives sliders for unknown constants.

## Run it
No installation, build step or libraries are needed. Open `index.html` in a modern browser.

To use a local server instead (needs Python 3):

    python -m http.server 8000

Then visit http://localhost:8000

## Use it
1. Choose an example, or "My own question".
2. Enter each expression and its condition, for example `x^2+1` for `x<0`.
3. Enter the point or points (`0, 2`) and press "Check continuity".

## Files
    index.html       page layout
    css/style.css    styling, light and dark
    js/parser.js     reads expressions and conditions
    js/examples.js   built-in questions
    js/math.js       function values and limits
    js/graph.js      graph drawing
    js/app.js        results, sliders and buttons
    tests/run.js     checks the built-in examples

## Test (optional, needs Node.js 16 or later)
    npm test

## Publish with GitHub Pages
Settings > Pages > Deploy from a branch > main, / (root) > Save.

## Limitation
Limits are estimated numerically. Confirm unusual functions by hand.
