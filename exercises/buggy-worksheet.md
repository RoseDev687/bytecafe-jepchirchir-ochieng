# Debug Clinic — Bug Worksheet (exercises/buggy.html)

Columns: line | bug | fix | how I found it

| line | bug | fix | how I found it |
|------|-----|-----|----------------|
| ~4 | `<title>` came before `<meta charset>` | moved the charset meta tag above the title | i read the `<head>` and saw the title was declared before the charset, which is backwards — the browser should know the encoding first |
| ~5 | missing viewport meta tag (best-practice problem) | added `<meta name="viewport" content="width=device-width, initial-scale=1">` | i read the `<head>` and noticed there was no viewport meta tag, so the page wouldn't scale properly on phones/tablets |
| ~22 | missing semicolon after `font-family: Arial, sans-serif` | added the semicolon | i read the `body` rule and saw `font-family` had no semicolon before `background-color`, so the second rule broke |
| ~27 | `h1 { colour: darkblue; }` — British spelling | changed `colour` to `color` | i read the `h1` rule and spotted `colour`, which isn't a valid CSS property |
| ~31 | `h2 { text-transform: upper-case; }` — extra hyphen | changed `upper-case` to `uppercase` | i read the `h2` rule and saw `upper-case` with a hyphen, which isn't a valid CSS value |
| ~34 | `ol.books li::marker` — wrong list type | changed `ol` to `ul` | i read the selector and saw `ol`, but the HTML uses `<ul class="books">`, so the rule never matched |
| ~47 | `gap: 12 px` — space between number and unit | changed to `gap: 12px` | i read the `form` rule and saw `12 px` with a space, which CSS doesn't accept |
| ~60 | `button:hoover` — misspelled pseudo-class | changed `:hoover` to `:hover` | i read the button rule and saw `:hoover`, which isn't a real CSS pseudo-class |
| ~64 | `#Contact` — wrong case | changed to `#contact` | i read the selector and saw uppercase `Contact`, but the HTML form id is lowercase `contact`, so IDs are case-sensitive and it never matched |
| ~68 | `</style>` written as `<style>` | fixed the closing tag to `</style>` | i read the end of the style block and saw `<style>` instead of `</style>`, so the CSS block never closed properly |
| HTML | `<h3 class="card-tittle">` — typo in class name | changed `card-tittle` to `card-title` | i read the HTML and saw `card-tittle` (double t), but the CSS targets `.card-title`, so the styling never applied |
| HTML | `<label for="mail">` — mismatched `for` attribute | changed to `for="email"` | i read the label and saw `for="mail"`, but the email input has `id="email"`, so clicking the label never focused the input |

## Result

I found 10 CSS/HTML bugs plus the best-practice viewport issue, matching what the header comment described. I fixed each one and left human-style comments (using "i") in `buggy.html` right next to the fix so it's clear what was wrong and how I caught it.
