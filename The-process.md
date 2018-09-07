This checklist may be used to streamline the process for reaching quality.

Prior to reviewing with key stakeholders, it's recommended to perform this series of tests to build the confidence that you've met your customers' expectations and are able to deliver improved experiences.

## Testing checklist for the Web
1. Test each page for design and content issues
    1. Test screen sizes from viewport 1 to 6
    2. Test screen orientations
       1. Portrait
       2. Landscape
    3. Test word length and case
        1. Test smallest amount of text
        2. Test largest amount of text
        3. Case sensitivity
4. Test for localization (RTL, LTR)
    1. English
    2. Arabic
    3. Russian
    4. French
    5. Japanese
    6. Korean
2. Test for progressive enhancement
    1. Test complete browser matrix
    2. Test for zooming browser from 200% and 25% 
3. Test each component and pages for accessibility issues
    1. Test for keyboard accessibility
    2. Test for Mouse only interaction 
    3. Test for Touch interaction
    4. Test with High Contrast of OS
    5. Test without images
    6. Test for text only
    6. Test with a screen reader
    7. Test with VoiceOver
4. Add component to a realistic page
    1. Import and initialize component as an outside user would
    2. Pass typical data to the component, including handled and unhandled props
    3. Ensure component works in typical real-world cases

## Setup reviews
After development is complete it's a good idea to meet with key stakeholders for buy-in and acceptance. The following reviews can ensure everyone has time to evaluate and provide feedback prior to delivery.

* Perform a design review
* Perform a content review
* Perform a functional review
* Perform a performance review
* Perform code reviews

Use [ngrok](https://ngrok.com/) to securely tunnel your localhost to send test links, test on virtual machines, or test on other physical devices. When tunneling react pages, use the following format (replacing 7001 with your port):
`ngrok http -host-header=localhost 7001` 

## Finalization
Once you have finished the items above, your feature is complete and ready for completing the Pull Request.

## Comprehensive guidance
You can read more from [Mozilla](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Introduction) on cross browser testing and processes.

Where to report browser bugs?
* [Firefox](https://bugzilla.mozilla.org/)
* [Edge](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/)
* [Safari](https://bugs.webkit.org/)
* [Chrome](https://bugs.chromium.org/p/chromium/issues/list)
* [Opera](https://bugs.opera.com/wizard/desktop)
