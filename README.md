## Running

Install dependencies with `npm install` and start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Transformation of CSS

CSS from .svelte components gets compiled by inserting a generated class name onto the HTML elements that are part of the component and adjusting all of the selectors to enforce that rules stay local to the component. This is done by SvelteKit, but afterwards the CSS gets bundled by Vite for use by the browser.

## Location of generated CSS/sourcemaps

Sadly Vite does not support emitting CSS sourcemaps for full builds, but the development server transmits sourcemaps together with CSS. Because Vite supports hot reloading of CSS, this is done through JS files. This means that as far as I can tell the easiest way to see the actual generated CSS is in the `<style>` element in the head of the open development website. For convenience I have copy-pasted the contents of that element into `generated.css` in the root of the repository. The sourcemap is defined inline, I have pasted the decoded version into a comment.
