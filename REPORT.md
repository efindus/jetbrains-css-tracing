## Analysis

I'm going to analyze the styles of the `a` element inside of the `p`. I am using [https://www.murzwin.com/base64vlq.html](https://www.murzwin.com/base64vlq.html) for parsing the `mappings` section of the sourcemap. Also for some reason there is a newline at the start of the `generated.css`, so that is not an error.

1. `font-weight`:
    - Computed value: `700`
    - Rule in Styles page: `p.s-y_bCXRrkrYfP > :where(.s-y_bCXRrkrYfP):not(button)`
    - Line 16 in generated.css
    - `([26,0](#0)=>[15,0])`, therefore line 27 of original (`src/routes/+page.svelte`). That checks out!

1. `margin-bottom`
    - Computed value: `4px`
    - Rule in Styles page: no rule has `margin-bottom: 4px`, it's computed from `margin: 4px 2px;` shorthand from rule `.m.s-y_bCXRrkrYfP`!
    - Line 32 in generated.css
    - `([42,0](#0)=>[31,0])`, therefore line 43 of the original. Checks out!

1. `filter`
    - Computed value: `blur(1px)`
    - Rule in Styles page: the rule `.blur.s-y_bCXRrkrYfP` contains the exact property `filter: blur(1px)`, but there are also `.dynamic-blur.s-y_bCXRrkrYfP` and `.blur.s-y_bCXRrkrYfP:hover` (I forced element focus), which through CSS variables apply the exact same value. DevTools helpfully tell us that the hover rule has the highest specificity and therefore is the applicable rule for this property, but if the element wasn't hovered over the applied rule would've been solely determined using their location in the source file.
    - Line 24 in generated.css
    - `([34,0](#0)=>[23,0])`, therefore line 35 of the original. Checks out!

1. `font-family`
    - Computed value: `monospace`
    - Rule in Styles page: no rule applied on the element mentions the `font-familiy` property. DevTools helps us out, as in the inherited section we can find that the element inherited `font-family` from `p.s-y_bCXRrkrYfP`.
    - Line 36 in generated.css
    - `([46,0](#0)=>[35,0])`, therefore line 47 of the original. Checks out!

1. `color`
    - Computed value: `rgb(255, 0, 0)`
    - Rule in Styles page: the rule `a.s-y_bCXRrkrYfP` is the only rule on this element, which touches the `color` property, but it sets it to `inherit`. That means we need to go up the HTML tree to figure out where the value came from. Fortunately the DevTools once again aid us: in the inherited section we can see that the original property is `p.s-y_bCXRrkrYfP`, but that again applies something else: `color: red`. Apparently CSS comes with predefined values that compute to the regular `rgb` notation. Now, technically the computed value originated from the `p` element, but without the `color: inherit` property the computed value would just be the default link blue, regardless of the color of `p`... As such, I will choose to point to the `a.s-y_bCXRrkrYfP` rule, as usually if we are looking up a property we likely want to specifically change that property, not the color of the entire paragraph.
    - Line 11 in generated.css
    - `([21,0](#0)=>[10,0])`, therefore line 22 of the original. Checks out!

## Where stuff breaks down
As encountered in the analysis, there are a lot of cases when the resolution becomes non-trivial!

1. In case of the `filter` property we needed to look at rule specificity to figure out which of the 3 matches actually applied.
1. In case of the `font-family` property we needed to look up the inherited rule up the tree, as none of the rules applied to the `a` element defined the `font-family`.
1. The `color` case took this further and introduced ambiguity regarding the result we would want to show: on one hand the color is defined by the `p` element, but the `color: inherit` property is necessary for said color to apply to the `a` element.
