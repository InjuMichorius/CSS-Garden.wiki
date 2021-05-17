By far the easiest and weirdest custom option in CSS. Turns out, you can change the colors when you try to select something. There is not much to explain, you can only change text color and background color. It's not possible to add animations and/or change font properties.

```CSS
::selection {
    color: var(--red);
    background-color: var(--blue);
}
```