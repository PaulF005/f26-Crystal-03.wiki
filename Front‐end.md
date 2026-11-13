**Authors:**  

 RetroNuva10 - Benjamin Keckley - [bkeck003@odu.edu](mailto:bkeck003@odu.edu)  

# UI Standards
## Pixel Scaling
KIP uses one global pixel scale so the whole site stays consistent. It is defined in _pixel.scss.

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
## Testing
Execute unit and integration testing reports with:
bash ./gradlew test integrationTest jacocoTestReport 
## Frontend
Frontend unit tests use Vitest:
bash ./npmw test 