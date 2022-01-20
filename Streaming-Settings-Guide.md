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

# Capturable Overlay
The capturable overlay window is a copy of the overlay that appears behind your windows and like the scores window can be captured by OBS. Use a similar process as above to create a chroma key filter to remove the colored background (unlike the scores window you can choose a different color should you see it fit).

If you would like the capturable overlay to be transparent, try adjusting the opacity setting on the chroma key filter.