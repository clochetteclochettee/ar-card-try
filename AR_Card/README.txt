AR CARD — girl on the chair, swinging her legs

FILES
  index.html       the AR page (opens the camera, finds the card, plays the animation)
  girl_chair.glb   girl + chair, LegSwing_Loop animation, web-optimised (3 MB)
  card.mind        tracking data for your card (Greedent card, s10DF 057/067) - included
  card.jpg         the card image, only used by the ?preview test mode

1) CARD TRACKING FILE
   Already done for your card. To use a different card later:
   https://hiukim.github.io/mind-ar-js-doc/tools/compile  -> upload card image -> Start -> Download
   Rename the download to card.mind and put it in this folder.
   Good targets: lots of detail and contrast, not symmetric, not mostly blank.

2) HOST IT (camera needs HTTPS)
   Easiest: https://app.netlify.com/drop  -> drag this whole folder in -> you get an https:// link.
   Or GitHub Pages: new repo, upload these files, Settings > Pages > Deploy from branch.

3) QR CODE
   Make a QR of the https link (any QR generator) and print it on the card.
   Scan -> tap Start -> allow camera -> point at the card.

TEST ON A LAPTOP
   Open  https://your-link/?preview  to see the model on a virtual card without the camera.

TWEAKS (top of the <script> in index.html)
   MODEL_HEIGHT  size of the girl relative to the card width (default 0.9)
   OFFSET        move her around on the card
