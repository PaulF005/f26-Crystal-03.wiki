**Authors:**  

 RetroNuva10 - Benjamin Keckley - [bkeck003@odu.edu](mailto:bkeck003@odu.edu)  
 Jelmo009 - Jannah Elmousalami - [jelmo009@odu.edu](mailto:jelmo009@odu.edu)
 2011NissanAltima - Brendyn Macaluso - [bmaca003@odu.edu](malito:bmaca003@odu.edu)

# UI Standards
## Pixel Scaling
KIP uses one global pixel scale so the whole site stays consistent. It is defined in _pixel.scss. Use --pixel when setting dimensions that should follow the global scale. For example, width: calc(16 * var(--pixel)) sets the width to 16 scaled pixels.

## Fonts
KIP’s fonts are defined in _font.scss. Each font has a class and a default size, and the sizes are multiples of --pixel, so they change with the global scale.

| Class | Font | Default Size |
|-------|------|--------------|
| font-body | aseprite.ttf | 7 pixels |
| fond-field | c64esque.ttf | 16 pixels |
| font-title | BIOSfontII_.ttf | 16 pixels |
| font-title | ClassicShit.ttf | 16 pixels |
| font-title | MyHandwriting.ttf | 16 pixels |
| font-title | NameHereCondensed.ttf | 16 pixels |

These fonts are in f26-Crystal-03/src/main/webapp/content/fonts

To change a default size, edit its variable (for example --font-body-size) in _font.scss.

To add a black outline to text, add the pixel-outline class.

## Colors
KIP’s colors are defined as variables in _palette.scss. Use the variable instead of a raw hex code. These are the default values, which cover most if not all of the colors on the website.


KIP brand
+ --ui-kip-violet: #4b4b98
+ --ui-kip-purple: #222034
+ --ui-kip-gold: #a3843c


Windows
+ --ui-window-background: #bac4ca
+ --ui-window-background-dim: #9eacb4
+ --ui-window-shadow: #000


Buttons
+ --ui-button-center: #b7b7b7
+ --ui-button-highlight: #fff
+ --ui-button-frame: #bac4ca
+ --ui-button-shadow: #000
+ --ui-button-gold: #8a6f30
+ --ui-button-gold-hover: #b8963f


Answers
+ --ui-answer-correct: #1e9643
+ --ui-answer-neutral: #df7126
+ --ui-answer-incorrect: #ac3232


Images
Pixel image styles are defined in _image.scss. Use the pixel-image class and set --image-width to the image’s width in pixels. The height adjusts automatically.

<img class="pixel-image" src="content/images/ui/logo_kip.png" style="--image-width: 16" alt="KIP logo" />

Use meaningful alt text for images that communicate information. Decorative images can use alt="".


Accessibility and Responsiveness
Check that controls can be used with a keyboard and have visible focus indicators. Use labels for form fields and make sure text has enough contrast against its background.

Check pages at different screen sizes and pixel scales. Text and controls should remain readable and should not overlap or be cut off.


Running the Frontend
KIP requires Node.js 24.20.0 or newer. Install dependencies and start the frontend with:

npm install
npm start

The frontend is available at http://localhost:4200. The backend must also be running for features that use the API, such as signing in.


## Testing
Execute unit and integration testing reports with:
bash ./gradlew test integrationTest jacocoTestReport 
## Frontend
Frontend unit tests use Vitest:
bash ./npmw test 