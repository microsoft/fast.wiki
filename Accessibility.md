FAST-DNA has worked diligently from the ground up to build a component framework that meets all WCAG 2.0 AA standards. Every new component or website revision involves a rigorous approval process to validate and document compliance.

## Microsoft accessibility
Active collaboration occurs with both Microsoft’s legal, accessibility, and marketing teams to deliver inclusive and accessible experiences. Additionally, Deque has been instrumental in helping us achieve our accessibility goals.

To learn more about Microsoft's commitment visit their [accessibility](https://www.microsoft.com/en-us/accessibility) website.

### Internal resources
For employees of Microsoft there are a few additional resources available.

+ [Microsoft Accessibility Standards (MAS)](https://microsoft.sharepoint.com/teams/msenable/Pages/AccessibilityStandard.aspx)
+ [When to include accessibility](https://mscomaccessibility.azurewebsites.net/best-practices)
+ [Building accessibility into Microsoft websites](https://mscomaccessibility.azurewebsites.net)

## Animation accessibility
* End users should have a mechanism to reduce or remove animations from their experience. The Safari devs have proposed a media query for reduced animation. ("prefers-reduced-motion")
* Some users with vestibular disorders or other cognitive disabilities have problems with movement. A safe fallback for nearly all users is fade animations.
* Flashing animations can cause seizures and should be avoided.
Good data on the accessibility of animation is scarce.

Compliments of [@rachelnabors](https://github.com/rachelnabors)

## Browsers
The base component packages support IE10+ and all modern browsers.

### Find a bug in a browser?
* [Edge](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/)
* [Chrome](https://www.chromium.org/for-testers/bug-reporting-guidelines)
* [Narrator](https://microsoft.visualstudio.com/OS/_workitems?_a=new&witd=Bug) including path "OS\Core\DEP\UXP-User Experience Platform\Accessibility\Narrator"