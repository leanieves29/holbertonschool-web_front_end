# CSS - Advanced

This project introduces advanced CSS concepts through a series of web pages for the fictional company **Techium**. Topics include selectors, the box model, positioning, float-based grid systems, pseudo-classes, gradients, transforms, and animations.

## Images

The `images/` directory contains ten high-resolution Unsplash images and the provided favicon and logos:

- `pic-about-01.jpg`
- `pic-work-01.jpg` through `pic-work-03.jpg`
- `pic-article-01.jpg` through `pic-article-03.jpg`
- `pic-person-01.jpg` through `pic-person-03.jpg`
- `favicon.jpg`, `logo-black.png`, and `logo-white.png`
- `styles/1-style.css`: Effortless transitions when scrolling. Smooth scrolling on the `html` element with `scroll-behavior: smooth`.
- `styles/2-style.css`: Do you know your color values? Sets the text colors for body, anchors, `card-category` and `section-tagline`, and hides `visually-hidden` elements.
- `styles/3-style.css`: Reuse and repeat. Defines the color custom properties on `:root` and uses them for `body`, anchors, `card-category` and `section-tagline`.
- `styles/4-style.css`: Variables for storing certain font types. Defines `font-family-base` and `font-family-title` on `:root` and uses them for `body` and the six heading levels.
- `styles/5-style.css`: Variables for the font size. Defines the `font-size-*` custom properties, sets `html` to 62.5% and `body` to `font-size-medium`.
- `styles/6-style.css`: Variables for the font-weight. Defines `font-weight-regular` and `font-weight-bold` on `:root` and uses them for `body` and the headings.
- `styles/7-style.css`: Integrating Google Fonts into the CSS file. Adds `Open Sans` as the first choice for `font-family-base` and `Raleway` for `font-family-title`.
- `styles/8-style.css`: Defining line heights. Defines the `line-height-*` custom properties on `:root` and sets the `body` line height to `line-height-base`.
- `styles/9-style.css`: Links are decorated by default, time to remove them. Removes the text decoration from anchor elements with `text-decoration: none`.
- `styles/10-style.css`: Centering the section titles. Adds the `section-header-align` custom property and uses it for the `section-header` class.
- `styles/11-style.css`: Add more styles to the section tagline. Adds the `section-tagline-transform` custom property and styles `section-tagline` with the title font, uppercase text and bold weight.
- `styles/12-style.css`: Adding more styling to the section title. Adds the `section-title-margin` and `section-title-color` custom properties and a `section-title` rule.
- `styles/13-style.css`: Pseudo classes. Styles the link, visited, hover and active states of anchors in that order.
- `styles/14-style.css`: Resetting the CSS stylesheet for browser consistency. Adds necolas' `normalize.css` to the stylesheet.
- `styles/15-style.css`: Add universal box-sizing. Adds a rule for `*`, `*::before` and `*::after` that sets `box-sizing: border-box`, placed just before the `html` rule.
- `styles/16-style.css`: Styling the container. Adds a `container` rule that sets the width to `960px` and evenly distributes the left and right margins with `auto`.
- `styles/17-style.css`: Adding padding to sections. Adds padding custom properties and applies them to `section`, `section-header`, `section-body`, `section-footer` and `footer`.
- `styles/18-style.css`: Customizing the navbar. Floats `navbar-menu` to the right, adds the nav item custom properties and styles `nav`, `nav-item`, `nav-link` and the link hover color.
- `styles/19-style.css`: Grid styling and custom variables. Adds the `section-tagline-margin` property, the `row` list and column classes, and the footer copyright and list styles.
- `styles/20-style.css`: Clear the context of the grid. Adds a `row::after` rule that clears the floated columns.
- `styles/21-style.css`: Simplify the col- selector. Moves the shared `float` and `padding` into a `[class^="col-"]` rule, leaving only the widths on `col-1-3` and `col-1-2`.
- `styles/22-style.css`: Add a dark theme to sections. Redefines `text-color` and `section-title-color` and sets a black background for `data-section-theme="dark"`.
- `styles/23-style.css`: Fix issues for dark theme. Colors `footer-address` with `text-color`, displays `social-link` as a block and fills its `svg` icons with `text-color`.
- `styles/24-style.css`: Add background and hover state to services. Removes the margin on the service card titles and styles the service card links and their hover state.
- `styles/25-style.css`: Add border to the button. Adds the button custom properties, the `button` class and its hover state, and a white `button-color` for the dark theme.
- `styles/26-style.css`: Add border radius to images. Centers the testimonial cards, makes the `card-avatar` images round and styles the `cite` names.
- `styles/27-style.css`: Styling the section hero. Sets the hero background size, adds a bottom margin to its title and pads `section-inner`.
- `styles/28-style.css`: Fixing the header and menu navigation bar. Adds the header custom properties, pads the `header` and positions the `header-logo` link.
- `styles/29-style.css`: Styling and custom properties for the nav. Changes `nav-item-link-hover` to white and adds a `::before` bar that appears when a nav item is hovered.
- `styles/30-style.css`: Fix the works section. Positions the `card-work` cards, crops the images, adds the dark hover overlay and shows the title and its clickable link on hover.
- `styles/31-style.css`: Add quotes decoration on testimonials. Positions `card-quote` relatively and adds a large light grey opening quote mark with `::before`.
- `styles/32-style.css`: Incorporating transitions. Adds the transition custom properties, scales the `card-work` image and outer box on hover, and adds transitions to the nav bar, the button hover and the work cards.

## Requirements

- Use valid HTML5 and CSS (checked with the W3C validator).
- Files are interpreted in Chrome 78.x.
- Start every file with a comment describing its task.
- End every file with a newline.
- Always spell the company name **Techium**.
