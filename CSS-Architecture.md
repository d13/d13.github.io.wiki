# CSS Architecture

## Patterns

Styles and patterns are layered and loaded by scope, specificity and extensibility.

## Naming

I prefer BEM-style naming, but with some added syntax.

**BEM** uses this convention: `.block__element--modifier`

- **Blocks** represent the outer boundary of a pattern.
- **Elements** represent children of blocks.
- **Modifiers** represent variants to blocks and elements.

A couple spins I like to add to this are **states** and **namespaces**:

**States** represent stateful changes to blocks or elements with the convention: `.is--state`

**Namespaces** prefix classnames to give for more clarity to the type of pattern it represents: `.c-menu` is a type of component.

---

## Example

```
<body class="t-home">
    <header class=”c-header t-home__header”>
        <div class=”c-header__brand”>Brand</div>
        <nav class=”c-menu c-header__menu”>
            <ul class=”c-menu__list”>
                <li class=”c-menu__item”>
                    <a class=”c-menu__link is--active” href="#">Link 1</a>
                </li>
                <li class=”c-menu__item”>
                    <a class=”c-menu__link” href="#">Link 2</a>
                </li>
                [...]
            </ul>
        </nav>
    </header>
    <main class=”t-home__content”>[...]</main>
    <footer class=”c-footer t-home__footer”>[...]</footer>
</body>
```