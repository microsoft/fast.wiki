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

## Progressive enhancement
Progressive enhancement asks to use the minimal barriers to entry of the experience as the design foundation.

* **Don't make assumptions about the user** because there are numerous ways that users can experience products. They can be on a phone, they can be on a screen reader, a text-only browser, maybe only half of the resources load, a CDN can be down, or a user may intentionally be disabling JavaScript. The point is we know very little about the user. Any company with millions of users, even a small percentage of bad experiences is still a lot of people.
* **Deliver a product that works to the most limited user** by limiting ourselves to designing for a most basic experience first, it allows us to build up from a solid foundation of a usable experience.
* **Design for mobile first** which helps to understand the absolute minimum viable product for users of the smallest screen sizes and allows features to progressively be enhanced as screen sizes increase.
	
### Comparing Progressive Enhancement to Graceful Degradation

The biggest fundamental difference between progressive enhancement and graceful degradation is where you start and how they allow you to move into the future.
 
With progressive enhancement, you start with the fundamentals and extend on top of that foundation for browsers that support it. There are several advantages here as this tends to get you on the right track with accessibility and bullet proofs you in many downgrade scenarios (JS turned off for example). This also has the advantage of being future proofed and makes sure new browsers have minimal risk of breaking pages.
 
Graceful degradation means you start with a fully functioning page on modern browsers then you attempt to back fill to solve for downgrade scenarios. This often means you end up with holes and can also mean (depending on how you downgrade) that future browsers may end up with issues. For example, you downgrade Firefox because it does not support a specific feature but a new version comes out that does, you may not pick up that feature in the new version despite it being capable of using it.