These guidelines help to improve readability and maintainability for consistency across this repository.

## Core principles
* Build for maintainability
* Build for scalability
* Build for performance

## Naming Conventions
* Avoid all abbreviations, except where common industry acronyms
* Use names that are clear and intuitive
* Use multiple names with hyphen delimiters
* Use semantic names instead of presentational

### JSS class-name contracts
JSS class-name contracts follow a BEM-like convention. Please reference (http://getbem.com/naming/)[http://getbem.com/naming/] to learn more about the naming concepts.

We have adjusted BEM slightly to transition it to work well in JavaScript. Because dashes (the character used to delimitate *modifiers*) cannot be used as JavaScript object keys without using string literals, we've changed our BEM names to be constructed out of purely underscores. A single underscore separates an element from a block while two underscores separate a modifier from a block or element.

```
BEM:  block__element--modifier
FAST: block_element__modifier
```

Within a block, element, or modifier, words should be camelCased:
```
anotherBlock_anotherElement__anotherModifier
```

## Spacing
* Use 4 spaces for tabs
* Use { open and close } brackets on new lines
* Use blank lines before and after conditions
* Use blank lines before the start of a new comment

## Code commenting
* For work to commplete later use `// TODO <issue number>: <title>`
* For work considered a hack use `// HACK <issue number>: <title>`
* Be verbose and do explain what you're doing and why you're doing it.
* Use `//` for single line comment blocks
* Use ` /* */` for multiple line comment blocks

## HTML
### Elements
* Use lower case HTML attributes, class names and identifiers
* Use Hungarian notation (e.g. frmShop) for id's

