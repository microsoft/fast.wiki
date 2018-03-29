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

### Spacing
* Use 4 spaces for tabs
* Use { open and close } brackets on new lines
* Use blank lines before and after conditions
* Use blank lines before the start of a new comment

### Code commenting
* When commenting inline with todo statements use `//TODO: [issue] : [description]` to ensure there is a work item to reconcile later
* Be verbose and do explain what you're doing and why you're doing it.
* Use `//` for single line comment blocks
* Use ` /* */` for multiple line comment blocks

### HTML
#### Elements
* Use lower case HTML attributes, class names and identifiers
* Use Hungarian notation (e.g. frmShop) for id's

#### Class names
Semantic objects use custom named CSS class selectors to improve maintainability and separation of concerns. Always include the proper scoping when building pages.

<table className="c-table o-divided" summary="Table of CSS naming conventions with descriptions and examples for how to use">
    <thead>
        <tr>
            <th scope="col">
                Name
            </th>
            <th scope="col">
                Code
            </th>
            <th scope="col" className="x-hidden-focus">
                Summary
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Context</td>
            <td>context-</td>
            <td>
                <p className="c-paragraph">
                    Selectors that represent a shift in behavior, style, and position within a page that can be applied to any HTML Element.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong> Sample pages may require vertical spacing between paragraphs.
                    <code>
                        .context-sample-page .c-paragraph &#123;
                            margin-top: 24px;
                        &#125;
                    </code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Component</td>
            <td>c-</td>
            <td>
                <p className="c-paragraph">
                    Selectors that represent default style and behavior of a component.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong>
                    <code>.c-button</code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Layout</td>
            <td>l-</td>
            <td>
                <p className="c-paragraph">
                    Selectors that are used for laying out components in a pattern or on a page.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong>
                    <code>.l-page, .l-grid, .l-column</code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Option</td>
            <td>o-</td>
            <td>
                <p className="c-paragraph">
                    Selectors that are used to implement scenario driven features of a component.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong>
                    <code>.o-overflow</code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Role</td>
            <td>r-</td>
            <td>
                <p className="c-paragraph">
                    Selector primarily used as a hook to apply styles to a certain region or area of code. Role selectors are always used in conjunction with a component, never on their own.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong>
                    <code>.r-sub-menu</code>
                </p>
                <p className="c-paragraph-3">This class is added to control the styles of a sub menu within a parent menu.</p>
            </td>
        </tr>
        <tr>
            <td>Theme</td>
            <td>theme-</td>
            <td>
                <p className="c-paragraph">
                    Theme selectors define component style inside a content area.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong> To change the style of components to display properly on a dark colored background.<code>.theme-dark</code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Type</td>
            <td>t-</td>
            <td>
                <p className="c-paragraph">
                    Type selectors are used to distinguish between different types of content. To be a type, the class must fulfill the following criteria:</p>
                <ul className="c-list">
                    <li>The options present need to be different depending on each type.</li>
                    <li>The data and/or information required is fundamentally different.</li>
                </ul>
                <p className="c-paragraph-3">
                    <strong>For example:</strong> For example, cards may have a content type, promotion type, category type, or a custom defined type.<code>.t-category</code>
                </p>
            </td>
        </tr>
        <tr>
            <td>Helpers</td>
            <td>x-</td>
            <td>
                <p className="c-paragraph">
                    Selectors that are used to add common stylistic modifications.
                </p>
                <p className="c-paragraph-3">
                    <strong>For example:</strong>
                    <code>.x-screen-reader</code>
                </p>
            </td>
        </tr>
    </tbody>
</table>