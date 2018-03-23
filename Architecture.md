A loosely coupled stack of technologies working together to enable a scalable, flexible, maintainable allowing rapid development and painless upgrades as technologies improve over time.

The different component packages are progressively enhanced, taking on expanded functionality as modern browsers release new features.

### Quality attributes
Anything built on FAST-DNA can expect the result to be production quality meeting the highest industry standards.

+ WCAG2.0 AA, Section 508, and [Microsoft Accessibility Standard compliance](https://www.microsoft.com/en-us/accessibility) .
+ Internationalized across 194 world markets and 15 regions.
+ Cross-browser compatibility in all modern browsers (Edge, Chrome, Safari, FireFox, Opera, IE 10+).
+ Progressively enhanced responsive and adaptive designs leveraging the power of modern browser features.
+ Tuned HTML with machine-readable microdata schemas supporting structured data standards from schema.org.
+ Each component is self-described, documented, and validated with [JSON Schemas](http://json-schema.org). 
+ Semantic and scalable HTML, CSS, and JavaScript coding practices.
+ Optimized for performance, extensibility, and flexibility.

### Dependencies
Dependencies are purposely limited to simplify the upgrade cycle. Due to the constantly changing nature of web technologies, it’s imperative to update more frequently with less friction and without customer impact.

* [picturefill.min.js](http://scottjehl.github.io/picturefill) for browser feature detection.
* [modernizr.min.js](https://modernizr.com) controls responsive images based on a variety of screen sizes, viewports, size, and resolutions.

## Component building blocks
Building blocks include all the parts (patterns, layouts, and components) used to construct website and application experiences.

Components include default styles and behaviors applied regardless of where on the page the component is located. More complex behaviors can be implemented using the [Animation library](https://github.com/microsoft/fast-animation).

## Name standards
Standard naming guidelines help to improve readability and thus maintainability.

### Class names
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