### Framework Changes
- Added surface color to the backgrounds of fields and table - make them stand out from the background - changed the input backgrounds too to color-bg so that there is contrast to the feild
- Updated the font sizes of labels to make it have a heavier weight
- Added padding and border radius to quote block

####
1. For each task in Part 3: which technique did you use (tokens, the overrides layer, a component variant, a utility, a more specific selector, or something else), and why that one?
- I chose to override the tokens for the colors since everythign else int eh framework ran from that
- I chose to create a new class for the events grid since it was very specific to that section
- I chose to simply take the classes from the widget and restyle them, since site.css is below the widget css, it overrided it

3. Task C: did the widget's CSS beat your framework's at first? Explain why, using what you know about cascade layers.
- Yes it did because my framework is classless and since the wedgets CSS used classes, the classes took precedence over my tag selectors

4. One decision: name one fix you put in your framework and one you put in site.css. Why does each belong where you put it?
- I changed the background color of clockquotes, fields, and table on the framework since that was an issue my whole framework did have and needed improvement on
- I changed the textarea color on the site.css since the framework relies on the inputs being in a field which the site particular one was not.
