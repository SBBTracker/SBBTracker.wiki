# Streamable Scores Window
The streamable scores window will append your scores to a window as you're playing. The window itself will appear behind other windows, and can be moved to be out of the way of your desktop icons.

To use this window in OBS do the following:

1. Create a window capture source for the "SBBTracker Scores" window.
2. Create a Chroma Key filter for the capture you created. (if you're using streamlabs try a Color Key filter first)
3. Try the following settings as a starting point. You can tweak them to your liking
  * Key Color Type - Custom
  * Key Color - #00ffff (on streamlabs you can use 'Pick Screen Color' and click in the blue area.)
  * Similarity - 155
  * Smoothness - 1
  * Key Color Spill Reduction - 1000
4. Create a Crop/Pad filter with the following settings:
  * Left - 0
  * Top - 15
  * Right - 0
  * Bottom - 15
(This gets rid of the weird corners)

Once everything is setup, you can resize and move it to your liking. To reset scores, simply hit the reset button in the Streaming settings tab.
