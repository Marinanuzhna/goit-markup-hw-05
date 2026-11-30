# goit-markup-hw-05
Steps



1. Create a repository named `goit-markup-hw-05`

Use your work from Homework 4 as a base—either via a GitHub Template or by copying the files from the previous project into the new repository.



2. Create a modal window

Place the markup for the backdrop and the modal in `index.html` after the footer; add the styles in `modal.css`. They should be hidden by default and displayed when the `is-open` class is added to the backdrop.



3. Add forms

Include a subscription form in the footer and an application form within the modal. Each input must have a `name` attribute and an associated `<label>`.



4. Create a custom checkbox

Hide the original checkbox; the checkmark should come from an SVG sprite and appear via the `opacity` property.



5. Style the forms and states

Implement border and icon color changes on focus, as well as transitions for hover and focus states, following the design mockup.



6. Verify and submit

Run the validator, use Prettier, deploy to GitHub Pages, and submit via the LMS. If something doesn't match up, refer to the assignment execution plan at the end of the module—it breaks down the entire sequence of steps. Requirements

Project

All styles are written in separate files within the `css` folder and are correctly linked.
File names contain no Cyrillic characters or spaces—only English letters, numbers, and words.
The code is formatted using Prettier.
All text content and images are taken from the design mockup.
The `modern-normalize` style normalizer (minified version) is included.


Modal Window

The backdrop has an `id`: `<div id="modal">`.
The markup and styling for the backdrop (the dark, semi-transparent background) are located in `index.html` after the footer.
The backdrop covers 100% of the viewport's height and width and is fixed in position.
The markup and styling for the modal window itself are located after the footer.
Modal window styles are defined in the `modal.css` file.
The modal window is centered within the backdrop (both vertically and horizontally).
The close button is positioned in the top-right corner of the modal.
By default, the modal window and backdrop are hidden.
The `is-open` class on the backdrop reveals both the backdrop and the modal window.
Icons inside input fields are vertically centered.


Form Markup

All elements from the design mockup are included in the markup.
HTML tags are used according to their semantic meaning.
The subscription form in the footer is fully marked up with all its elements.
The application form in the modal window is fully marked up with all its elements.
All input fields have a `name` attribute assigned.
The `name` values ​​are descriptive and accurately reflect the purpose of each field.
Every input field has an associated `<label>`.
Input fields are assigned... Placeholder included if a hint text is present in the design
Form submission buttons are assigned `type="submit"`
All new form icons have been added to the `icons.svg` sprite
The `<textarea>` has a fixed size—users cannot resize it


Custom checkbox

The original checkbox for accepting the license agreement is hidden
The checkbox is custom-styled using a vector checkmark from the SVG sprite
Checkbox structure:
<div>
<input name="" id="" />
<label for="">
<span>
<svg width="" height="">
<use href="" />
</svg>
</span>
<span>I accept the terms and conditions of the <a href="#">Privacy Policy</a></span>
</label>
</div>

The checkmark appears and disappears via `opacity` rather than color changes


Styling and states

Subscription form elements in the footer are styled
Application form elements in the modal window are styled
When an input is focused, its border and icon change color (as per the design)
`width` and `height` attributes are explicitly defined for icons in the HTML
Transitions are applied to all hover and focus effects (color, background, shadow): duration 250ms, timing function `cubic-bezier(0.4, 0, 0.2, 1)`
