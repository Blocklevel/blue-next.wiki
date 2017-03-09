Blue uses PostCSS. A a tool for transforming styles with JS plugins. These plugins can lint your CSS, support variables and mixins, transpile future CSS syntax, inline images, and more.

> PostCSS can do the same work as preprocessors like Sass, Less, and Stylus. But PostCSS is modular, 3-30 times faster, and much more powerful.

# CSS modules
Each component gets its own CSS file, which is scoped to that component. The magic happens at build time, when local class names – which can be super simple without risking collisions – are mapped to automatically-generated ones and exported as a JS object literal to use within Vue:


``` vue
<style module>
  .title {
    border: 1px solid red;
  }
</style>
<template>
  <h2 :class="title">Title</h2>
</template>
```

The above example will be compiled to the following CSS:
``` css
.sEJDwdj2z {
  border: 1px solid red;
}
```
And HTML:
``` html
<h2 class="sEJDwdj2z">Title</h2>
```

# Composition

It's possible to compose selectors.

``` css
.className {
  color: green;
  background: red;
}

.otherClassName {
  composes: className;
  color: yellow;
}
```

There can be multiple `composes` rules, but `composes` rules must be before other rules. Extending works only for local-scoped selectors and only if the selector is a single class name. When a class name composes another class name, the **CSS Module** exports both class names for the local class. This can add up to multiple class names.

It's possible to compose multiple classes with `composes: classNameA classNameB;`.

# Dependencies

It's possible to compose class names from other **CSS Modules**.


``` css
.otherClassName {
  composes: className from "postcss!./style.css";
}
```

Note that when composing multiple classes from different files the order of appliance is *undefined*. Make sure to not define different values for the same property in multiple class names from different files when they are composed in a single class.

Note that composing should not form a circular dependency. Elsewise it's *undefined* whether properties of a rule override properties of a composed rule. The module system may emit an error.

Best if classes do a single thing and dependencies are hierarchic. 

There are a few dependencies defined in `variables.js`:

| File | Description |
|--------|--------|
| **common.css** | Some common snippets. Mostly resetting. |
| **page.css** | Shared compose styles for pages across your app. |
| **grid.css** | Flexbox grid and columns |
| **visibility.css** | Breakpoint based show/hide classes |
| **button.css** | Buttons used across the project |
| **list.css** | Lists used across the project |
| **icon.css** | Icons used across the project |
| **typography.css** | All font-families, font-sizes, text-styles, text-transform, colors etc. Never combile from this file directly. Instead make a heading or type class in heading.css/type.css and compose that class. |
| **heading.css** | Headings used across the project. |
| **type.css** | Type used across the project. |

These compose classes can be used as follow:

```css
.title {
  composes: heading-1 from $heading;
}
```

# Exceptions
When you want to have global instead of scoped styles you can wrap them in a `:global` selector. 

```css
:global {
  .my-global-class {
    position: relative;
  }
}
```

See [CSS Module docs](https://github.com/css-modules/css-modules#exceptions) for more information.

# Typography
All typography is defined in `style/compose/type/typography.css`. Here you will find font-families, font-sizes, colors and text-transforms. Avoid composing this file directly. Instead define a heading or type to use in your project.

## Headings
Out of the box Blue comes with 6 default heading styles (h1-h6). These can be found in `style/compose/type/heading.css`. Every heading also comes with a `<small>` tag. This will set the font-size to 65% of the original font-size. For example:


```html
<h1 :class="$style.heading">I am 36px</h1>
<h1 :class="$style.heading"><small>I am 23.4px</small></h1>
```

```css
.heading {
  composes: heading-1 from $heading;
}
```

## Type
Besides headings Blue also offers type styles.  These can be found in `style/compose/type/type`. They work the same as headings.

Adjust heading/type styles to your project needs and if you spot any inconsistencies or realise you are creating way too many headings be sure to discuss it with a designer.

# Breakpoints
Blue CSS is mobile first. The following media-queries are defined:

| Description | Variable | Query |
|--------|--------|--------|
| Small devices (tablets, 768px and up) | `$s` | `min-width: 769px`
| Medium devices (desktops, 992px and up) | `$m` | `min-width: 992px`
| Large devices (large desktops, 1200px and up) | `$l` | `min-width: 1200px`
| Extra Large devices (x-large desktops (imac), 1440px and up) | `$xl` | `min-width: 1440px`

# Layout

## Page
Define your generic page styles here. For example wrappers or stuff you need to reuse across different pages. Be sure to keep this file as small as possible. If you share a lot of styles between different components you should consider creating a layout component:

```html
<my-layout-component>
  <p>Visually sharable layout :)</p>
</my-layout-component>
```

## Grid
Blue comes with a flexbox grid. These styles can be composed in any component. Columns should always be wrapped in a flex-wrapper. The following example results in:

* A full width, one column grid. (All columns are 1/1).
* At breakpoint `$m` it will have 3 even columns (All columns are 1/3).
 
```html
<div :class="$style.flexWrapper">
  <div :class="$style.col">1/3</div>
  <div :class="$style.col">1/3</div>
  <div :class="$style.col">1/3</div>
</div>
```

```css
.flex-wrapper {
  composes: flex-grid from $grid;
}

.col {
  composes: col-1-1 from $grid;
  composes: col-m-1-3 from $grid;
}
```

### Columns
The grid comes with 12 fluid columns:

![Columns](https://d3vv6lp55qjaqc.cloudfront.net/items/1T1B2A0d2C1U2F2h3T3B/Image%202017-03-09%20at%209.33.58%20PM.png?X-CloudApp-Visitor-Id=1390331&v=cfebed96)

#### Example:

```css
  .flex-grid {
    composes: col-1-4 from $grid;
  }
```

### Breakpoints
All grid and column styles can be composed for specific breakpoints as well:

```css
.flex-grid {
  composes: flex-grid from $grid;
}

.col {
  composes: col;
  composes: col-1-1 from $grid;
  composes: col-s-1-2 from $grid;
  composes: col-m-1-4 from $grid;
  composes: col-l-1-6 from $grid;
}
```

The above code will result in the following:

![Responsive cols](https://d3vv6lp55qjaqc.cloudfront.net/items/001a462W183X1W1J061f/Screen%20Recording%202017-03-09%20at%2009.50%20PM.gif?X-CloudApp-Visitor-Id=1390331&v=a016739c)

### Vertical alignment

![Vertical alignment](https://d3vv6lp55qjaqc.cloudfront.net/items/0t0B2a1U2E3t0N3z003q/Image%202017-03-09%20at%209.35.55%20PM.png?X-CloudApp-Visitor-Id=1390331&v=01a382b2)

| Compose | Renders | Description |
|--------|--------|--------|
| `align-top` | `align-items: flex-start;` | Aligns columns to top |
| `align-middle` | `align-items: center;` | Aligns columns to middle |
| `align-bottom` | `align-items: flex-end;` | Aligns columns to bottom |

These compose styles can only be applied to a flex-grid wrapper.

#### Example:

```css
  .flex-grid {
    composes: flex-grid align-middle from $grid;
  }
```

### Horizontal alignment

![Horizontal alignment](https://d3vv6lp55qjaqc.cloudfront.net/items/2s1S2p2q3O410j031W0A/Image%202017-03-09%20at%209.38.31%20PM.png?X-CloudApp-Visitor-Id=1390331&v=6125e11d)

| Compose | Renders | Description |
|--------|--------|--------|
| `align-left` | `justify-content: flex-start;` | Aligns columns to left |
| `align-center` | `justify-content: center;` | Aligns columns to center |
| `align-right` | `justify-content: flex-end;` | Aligns columns to right |

These compose styles can only be applied to a flex-grid wrapper.

#### Example:

```css
  .flex-grid {
    composes: flex-grid align-center from $grid;
  }
```

### Align self
Column specific alignment.

| Compose | Renders | Description |
|--------|--------|--------|
| `align-self-top` | `align-self: flex-start;` | Aligns this column to top |
| `align-self-middle` | `align-self: center;` | Aligns this column to center |
| `align-self-bottom` | `align-self: flex-end;` | Aligns this column to bottom |

These compose styles can only be applied to a column.

#### Example:

```css
  .col {
    composes: col-1-2 align-self-top from $grid;
  }
```

### Align content
Aligns a flex container's lines within when there is extra space in the cross-axis, similar to how justify-content aligns individual items within the main-axis.

**Note:** this property has no effect when there is only one line of flex items.

![Spacing](https://d3vv6lp55qjaqc.cloudfront.net/items/3S0n1O1q1L461X1L0i2F/Image%202017-03-09%20at%209.45.08%20PM.png?X-CloudApp-Visitor-Id=1390331&v=60a65c56)

#### Space around
Lines evenly distributed with equal space around each line.

Example:

```css
.flex-grid {
  composes: flex-grid space-around from $grid;
}
```

#### Space between
lines evenly distributed; the first line is at the start of the container while the last one is at the end.

##### Example:

```css
.flex-grid {
  composes: flex-grid space-between from $grid;
}
```

### Gutters

Using a transparent border combined with background-clip: padding-box enables you to use percentages on cols without the need to calc gutters.

> **Important:** When using gutters be sure to compose the corresponding gutter-fix on the flex-grid wrapper:

```css
.flex-grid { 
  compose: gutfix-small from $grid;
}
```

**Note:** If you need a solid border around your column use an extra div inside the column.

![Gutters](https://d3vv6lp55qjaqc.cloudfront.net/items/1S352Z262Q272A473o1p/Image%202017-03-09%20at%2010.13.51%20PM.png?X-CloudApp-Visitor-Id=1390331&v=475cfce3)

#### Static gutters:

| Compose | Size |
|--------|--------|
| `.gut-xsmall` | 8px |
| `.gut-small` | 16px |
| `.gut-medium` | 24px |
| `.gut-large` | 32px |

#### Fluid gutters:

| Compose | Size |
|--------|--------|
| `.gut-fluid` | 0.5vw |
| `.gut-fluid` | 1vw |
| `.gut-fluid` | 2vw |
| `.gut-fluid` | 3vw |

These styles should only be composed on the column.

#### Example:

```css
.flex-grid { 
  compose: flex-grid gutfix-small from $grid;
}

.col {
  composes: col-1-4 gut-small from $grid;
}
```

### Push
Push columns to the right based on col width.

![Push](https://d3vv6lp55qjaqc.cloudfront.net/items/262a3H1E0P263i0a1c06/Image%202017-03-09%20at%2010.21.13%20PM.png?X-CloudApp-Visitor-Id=1390331&v=429fdc22)

#### Example:

```css
.col {
  composes: col-1-4 push-1-3 from $grid;
}
```

## Visibility
Compose these styles to show/hide content based on viewport width.

There are 2 types of visible classes:

1. .`size`-iso-`type`:
This will only show on the specified (isolated) `size`
2. .`size`-`type`:
This will show on the specified `size` and above

| Visible?  | default | `$s` | `$m` | `$l` | `$xl` |
|----|----|----|----|----|----|
| `xsmall-block` | **Yes**  | **Yes**  | **Yes**  | **Yes**  | **Yes**  |
| `small-block` | No  | **Yes**  | **Yes**  | **Yes**  | **Yes**  |
| `medium-block` | No  | No  | **Yes**  | **Yes**  | **Yes**  |
| `large-block` | No  | No  | No  | **Yes**  | **Yes**  |
| `xlarge-block` | No  | No  | No  | No  | **Yes**  |
| `xsmall-iso-block` | **Yes**  | No  | No  | No  | No  |
| `small-iso-block` | No  | **Yes**  | No  | No  | No  |
| `medium-iso-block` | No  | No  | **Yes**  | No  | No  |
| `large-iso-block` | No  | No  | No  | **Yes**  | No  |
| `xlarge-iso-block` | No  | No  | No  | No  | **Yes**  |

**Tip:** If you need `inline-block` elements instead of `block` elements you can change `block` to `inline-block`.

### Example:

```css
.show-from-medium {
  composes: medium-block from $visibility;
}

.only-on-xsmall {
  composes: xsmall-iso-inline-block from $visibility;
}
```

# UI

## Buttons
Contains all buttons needed in the project.

## Icons
Contains icons buttons needed in the project.

## Lists
Contains all lists needed in the project.

# Common
Useful css snippets for easier development. Put all your helpers and resets here.