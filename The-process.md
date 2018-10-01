Prior to reviewing with key stakeholders, it's recommended to perform this series of tests to build the confidence that you've met your customers' expectations and are able to deliver improved experiences.

## Quality checklist
1. Test each page for design and content issues
    1. Test screen sizes from viewport 1 to 6
    2. Test screen orientations
       1. Portrait
       2. Landscape
    3. Test word length and case
        1. Test smallest amount of text
        2. Test largest amount of text
        3. Case sensitivity
2. Test for localization (RTL, LTR)
    1. English
    2. Arabic
    3. Russian
    4. French
    5. Japanese
    6. Korean
3. Test for progressive enhancement
    1. Test complete browser matrix
    2. Test for zooming browser from 200% and 25% 
4. Test each component and pages for accessibility issues
    1. Test for keyboard accessibility
    2. Test for Mouse only interaction 
    3. Test for Touch interaction
    4. Test with High Contrast of OS
    5. Test without images
    6. Test for text only
    6. Test with a screen reader
    7. Test with VoiceOver
5. Add component to a realistic page
    1. Import and initialize component as an outside user would
    2. Pass typical data to the component, including handled and unhandled props
    3. Ensure component works in typical real-world cases

## Manual testing
There is a [FAST-DNA documentation site for MSFT Components](https://msft-docs.fast-dna.net) that includes built in developer and testing tools to manually test.

Additionally, there are services included in FAST-DNA under `./build/testing` that can be used for comprehensive testing. 

### Visual Cross browser testing with Sauce Labs
[Sauce Labs](https://saucelabs.com/beta/dashboard/builds) allows collaborators and contributors to execute automated tests against Selenium WebDriver on pre-configured browser matrix's. 

The cross browser testing strategy focuses on the differences between browser rendering engines. There are three different [configuration files](https://github.com/Microsoft/fast-dna/tree/master/build/testing) based on feature maturity of ongoing work. 

[Alpha](https://github.com/Microsoft/fast-dna/blob/master/build/testing/config-browsers.alpha.js) Immature feature development
```Javascript
$ node build/testing/sauce-labs/test-browsers.js alpha
```

[Beta](https://github.com/Microsoft/fast-dna/blob/master/build/testing/config-browsers.beta.js) Stable feature development
```Javascript
$ node build/testing/sauce-labs/test-browsers.js beta
```

[Release](https://github.com/Microsoft/fast-dna/blob/master/build/testing/config-browsers.release.js) Mature feature development
```Javascript
$ node build/testing/sauce-labs/test-browsers.js release
```

### Visual regression testing with Applitools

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
