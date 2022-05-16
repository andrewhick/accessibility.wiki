A list of resources I find useful for accessibility. A star (⭐) means that I use it regularly.

WCAG refers to Web Content Accessibility Guidelines.

## Accessibility regulations

* ⭐ [Make your website or app accessible and publish an accessibility statement](https://www.gov.uk/guidance/make-your-website-or-app-accessible-and-publish-an-accessibility-statement)
* [Public sector website accessibility statements - what you need to know](https://gds.blog.gov.uk/2018/11/21/public-sector-website-accessibility-statements-what-you-need-to-know/) by Anthony Ilona
* ⭐ [Public sector website and mobile application accessibility monitoring](https://www.gov.uk/guidance/public-sector-website-and-mobile-application-accessibility-monitoring)
* [Public sector accessibility regulations: common problems and how to avoid them](https://accessibility.blog.gov.uk/2021/04/23/public-sector-accessibility-regulations-common-problems-and-how-to-avoid-them/) by Chris Heathcote
* [Publishing accessible documents](https://www.gov.uk/guidance/publishing-accessible-documents)
* ⭐ [Sample accessibility statement](https://www.gov.uk/government/publications/sample-accessibility-statement)
* [Testing for accessibility](https://www.gov.uk/service-manual/helping-people-to-use-your-service/testing-for-accessibility)
* ⭐ [Understanding accessibility requirements for public sector bodies](https://www.gov.uk/guidance/accessibility-requirements-for-public-sector-websites-and-apps) - this is the first page we point people to around the regulations

## ARIA and coding

* [The difference between aria-label and aria-labelledby](https://tink.uk/the-difference-between-aria-label-and-aria-labelledby/) by Léonie Watson
* [Hiding content responsibly](https://kittygiraudel.com/2021/02/17/hiding-content-responsibly/) by Kitty Giraudel
* [How to make 'read more' links accessible](https://www.visionaustralia.org/services/digital-access/blog/how-to-make-read-more-links-accessible) by Vision Australia
* [Almost 50% got this accessibility question wrong (video)](https://www.youtube.com/watch?v=MO2Vs4sPMo4) - by Eric Eggert, about validating HTML
* ⭐ [W3: An alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) - to help when writing alt text
* [W3: ARIA in HTML](https://www.w3.org/TR/html-aria/)
* ⭐ [W3: ARIA roles](https://www.w3.org/TR/wai-aria/#role_definitions)
* [W3: Using ARIA](https://www.w3.org/TR/using-aria/) - including the first rule of ARIA: don't use ARIA
* [What the heck is ARIA?](https://www.lullabot.com/articles/what-heck-aria-beginners-guide-aria-accessibility) - a good introduction from Lullabot

## Components

* ⭐ [Alt text: Text descriptions and emotion rich images](https://tink.uk/text-descriptions-emotion-rich-images/) - about blank alt text, by Léonie Watson
* [Alt text: Thoughts on skin tone and text descriptions](https://tink.uk/thoughts-on-skin-tone-and-text-descriptions/) by Léonie Watson
* [Emojis and accessibility: how to use them properly](https://uxdesign.cc/emojis-in-accessibility-how-to-use-them-properly-66b73986b803) by Ryan Tan
* [Maps: A plan for accessible maps](https://www.benjystanton.co.uk/blog/a-plan-for-accessible-maps/) by Benjy Stanton
* [Tabs: Danger! Testing accessibility with real people](https://medium.theuxblog.com/danger-testing-accessibility-with-real-people-4515f72db648) - covering ARIA tabs, by Léonie Watson
* [Timeout: Accessible example](https://github.com/ministryofjustice/prison-visits-public/tree/main/vendor/assets/moj-timeoutprompt), used on the [prison visits](https://www.gov.uk/prison-visits) service (suspended due to Covid), from the Ministry of Justice
* [Timeout: Accessible timeout warning](https://github.com/hannalaakso/accessible-timeout-warning) by Hanna Laakso

## Checklists

* [A11y project checklist](https://www.a11yproject.com/checklist/) - covers WCAG in plain English. A mixture of best practice and levels A - AAA.
* ⭐ [My accessibility checklist](./Accessibility-checklist) - My attempt at making WCAG as usable and as simple as possible, as I couldn't find another checklist that did exactly what I wanted.
* [Ministry of Justice: a short checklist of accessibility checks for pull requests](https://github.com/ministryofjustice/accessibility-checklist)
* [This is WCAG](https://thisiswcag.com/) - a checklist with filters that lists tests against each success criterion
* [Trusted Tester](https://section508coordinators.github.io/TrustedTester/) - the US government's testing approach
* [WCAG, but in language I can understand](https://www.tempertemper.net/blog/wcag-but-in-language-i-can-understand) from tempertemper
* [Worcestershire County Council: SCULPT](https://www.worcestershire.gov.uk/sculpt) - Structure, Colour and contrast, Use of images, Links, Plain English, Tables

## Colour and contrast

### Contrast tools

* [Colour contrast checker](https://colourcontrast.cc/) - An elegant checker with sliders and WCAG status
* ⭐ [Contrast checker for multiple colours](https://www.andrewhick.com/colour/) - I made this! Pick and compare several colours at a time. Feedback welcome.
* ⭐ [Contrast checker on Glitch](https://contrast-checker.glitch.me/) - Simple, elegant checker for 3 colours
* [Contrast grid](https://contrast-grid.eightshapes.com/?version=1.1.0&background-colors=&foreground-colors=%23FFFFFF%2C%20White%0D%0A%23F2F2F2%0D%0A%23DDDDDD%0D%0A%23CCCCCC%0D%0A%23888888%0D%0A%23404040%2C%20Charcoal%0D%0A%23000000%2C%20Black%0D%0A%232F78C5%2C%20Effective%20on%20Extremes%0D%0A%230F60B6%2C%20Effective%20on%20Lights%0D%0A%23398EEA%2C%20Ineffective%0D%0A&es-color-form__tile-size=compact&es-color-form__show-contrast=aaa&es-color-form__show-contrast=aa&es-color-form__show-contrast=aa18&es-color-form__show-contrast=dnp) - generates a big contrast table for several colours
* [RandomA11y](https://www.randoma11y.com/#/?_k=o2venu) - generates a random accessible colour pair
* [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/) - Has WCAG status and sliders

### Articles on colour and contrast

* [Erik Kroes: Colour and contrast, what does it mean?](https://www.erikkroes.nl/blog/color-and-contrast/)
* [Sara Soueidan: A guide to designing accessible, WCAG-compliant focus indicators](https://www.sarasoueidan.com/blog/focus-indicators/) - a detailed guide covering new guidelines in WCAG 2.2
* [Si digital: Designing for colour blindness](https://medium.com/@sidgtl/designing-for-colour-blindness-b74a9d012ef2#.ythg0ytz7)
* [UX Movement: The myths of colour contrast accessibility](https://uxmovement.com/buttons/the-myths-of-color-contrast-accessibility/)
* [WebAIM: Evaluating colour and contrast - how hard can it be?](https://webaim.org/blog/contrast-how-hard-can-it-be/)

## Design

* [Accessibility drives aesthetics](https://uxdesign.cc/accessibility-drives-aesthetics-5aef77b5d2aa) by Alex Chen
* [Ham biscuit on](https://ericwbailey.design/writing/ham-biscuit-on/) - about the accessibility of visual cues, by Eric W Bailey
* [Why we need more accessibility designers (video)](https://www.youtube.com/watch?v=dQVrfS74xyM) from Anna E. Cook

## Disability

* [Ableism 101: What it is, what it looks like and what we can do to fix it](https://www.accessliving.org/newsroom/blog/ableism-101/) by Ashley Eisenmenger
* [Are you ready to be anti-ableist in 2021?](https://sheribyrnehaber.medium.com/are-you-ready-to-be-anti-ableist-in-2021-239103637949) by Sheri Byrne-Haber
* ⭐ [Accessibility and me](https://accessibility.blog.gov.uk/2016/07/01/accessibility-and-me-chris-moore/) by Chris Moore MBE
* ⭐ [5 most annoying website features I face as a blind person every single day](https://bighack.org/5-most-annoying-website-features-i-face-as-a-blind-screen-reader-user-accessibility/) by Holly Tuke
* [Personal disability stories](https://civilservice.blog.gov.uk/tag/disabilitystories/) from the Civil Service blog
* [Ten questions to ask yourself before writing about blindness](https://catchthesewords.com/ten-questions-to-ask-yourself-before-writing-about-blindness/) by Connor Scott-Gardner
* [Understanding disabilities and impairments - GOV.UK user profiles](https://www.gov.uk/government/publications/understanding-disabilities-and-impairments-user-profiles)
* [Voice of Choice: short video about speech synthesizers](https://vimeo.com/329423595)
* ⭐ [Web accessibility perspectives videos](https://www.w3.org/WAI/perspective-videos/) from W3C, illustrating how people with disabilities use the web

## General

* [5 arguments against accessibility and why they are wrong](https://www.craigabbott.co.uk/blog/5-arguments-against-accessibility-and-why-they-are-wrong) by Craig Abbott
* [Myths about web accessibility](https://alvaromontoro.com/blog/67989/myths-about-web-accessibility) by Alvaro Montoro
* ⭐ [Why bother with accessibility?](https://24ways.org/2013/why-bother-with-accessibility/) by Laura Kalbag

## Government services

* ⭐ [Doing a basic accessibility check if you cannot do a detailed one](https://www.gov.uk/government/publications/doing-a-basic-accessibility-check-if-you-cant-do-a-detailed-one/doing-a-basic-accessibility-check-if-you-cant-do-a-detailed-one)
* ⭐ [Guidance and tools for digital accessibility](https://www.gov.uk/guidance/guidance-and-tools-for-digital-accessibility) - this page links to most other gov.uk pages on accessibility
* ⭐ [Making your service accessible: an introduction](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction) - covering what to do through the lifecycle of a service
* [Services for government users](https://www.gov.uk/service-manual/design/services-for-government-users)
* [Understanding WCAG 2.1](https://www.gov.uk/service-manual/helping-people-to-use-your-service/understanding-wcag)
* [Using progressive enhancement](https://www.gov.uk/service-manual/technology/using-progressive-enhancement) - about making pages work with just HTML
* [WCAG primer](https://alphagov.github.io/wcag-primer/) - helping to understand WCAG in more detail

## Mobile

* [BBC mobile accessibility guidelines](https://www.bbc.co.uk/accessibility/forproducts/guides/mobile)
* [Mobile accessibility settings research](https://accessibility.q42.nl/) by Q42

## PDF

* [Acrobat and accessibility](https://webaim.org/techniques/acrobat/acrobat) from WebAIM
* [PDF: Unfit for human consumption, 20 Years later](https://www.nngroup.com/articles/pdf-unfit-for-human-consumption/) by Jakob Nielsen and Anna Kaley
* ⭐ [Why GOV.UK content should be published in HTML and not PDF](https://gds.blog.gov.uk/2018/07/16/why-gov-uk-content-should-be-published-in-html-and-not-pdf/)

## Reference

* [Accessibility Developer Guide](https://www.accessibility-developer-guide.com/knowledge/) - an accessibility reference from <span lang="de">Zugang für Alle</span> (Access for All)
* [Accessibility dos and don'ts posters](https://github.com/UKHomeOffice/posters/tree/master/accessibility/dos-donts/posters_en-UK)
* [A11y Project](https://www.a11yproject.com/) - a wide range of accessibility resources
* [A11y Style Guide](https://a11y-style-guide.com/style-guide/) - a set of accessible components
* [Co-op digital accessibility standards](https://www.coop.co.uk/accessibility/standards)
* [Department for the Environment, Food and Rural Affairs accessibility guidance](https://github.com/DEFRA/qa-test/wiki/Accessibility)
* [Department for Work and Pensions accessibility manual](https://accessibility-manual.dwp.gov.uk/)
* [Her Majesty's Revenue and Customs (HMRC) accessibility repository](https://github.com/hmrc/accessibility)
* [Jessica Oddi's accessibility resources](https://www.jessicaoddi.com/resources) - a nicely presented list of resources
* [Microsoft inclusive design](https://www.microsoft.com/design/inclusive/) - includes an illustration of permanent, temporary and situational disabilities in Inclusive 101
* [University of Minnesota Duluth - accessibility training](https://www.d.umn.edu/itss/training/online/webdesign/accessibility.html) - a huge list of accessibility resources
* [WebAIM: Quick reference - testing web content for accessibility](https://webaim.org/resources/evalquickref/)

## Tools

* [Accessibility tool audit results](https://alphagov.github.io/accessibility-tool-audit/)
* [Bookmarklets for accessibility testing](https://www.digitala11y.com/accessibility-bookmarklets-testing/) by Raghavendra Satish Peri
* [Known assistive technology bug lists](http://www.davidmacd.com/blog/bug-tracker-list.html) from David MacDonald
* ⭐ [Overlay factsheet](https://overlayfactsheet.com/) on the ineffectiveness of overlays
* [Qualweb](http://qualweb.di.fc.ul.pt/evaluator/) - automated checker used by the Portuguese and Danish governments
* [Results of the 2016 GOV.UK assistive technology survey](https://accessibility.blog.gov.uk/2016/11/01/results-of-the-2016-gov-uk-assistive-technology-survey/) by Chris Moore
* ⭐ [Text spacing bookmarklet](https://codepen.io/stevef/full/YLMqbo) by Steve Faulkner
* [Screen reader surveys](https://webaim.org/projects/) from WebAIM
* ⭐ [Validator bookmarklets](https://validator.w3.org/nu/about.html#extras) by Steve Faulkner
* [What we found when we tested tools on the world's least accessible webpage](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/) by Mehmet Duran

## Training

* [A11ycasts](https://www.youtube.com/watch?v=HtTyRajRuyY&list=RDCMUCnUYZLuoy1rq1aVMwx4aTzw&index=1) by Rob Dodson
* [Ten quick accessibility tests](https://www.youtube.com/playlist?list=PLTqm2yVMMUKWTr9XWdW5hJ9tk512Ow0SE) (YouTube videos from TetraLogical)
* [Training people to do accessibility reviews](https://accessibility.blog.gov.uk/2020/01/14/training-people-to-do-accessibility-reviews/) by Beverley Newing
* ⭐ [Udacity Web Accessibility Course](https://www.udacity.com/course/web-accessibility--ud891) - free course by Alice Boxhall and Rob Dodson, gets a bit javascripty at times but otherwise highly recommended

## Web Content Accessibility Guidelines (WCAG)

* ⭐ [These aren't the success criteria you're looking for ... (mis)adventures in WCAG 2.x interpretation and audits (video)](https://www.youtube.com/watch?v=I0tghv881ac) by Patrick Lauke, with some guidance on how to audit consistently
* [WCAG 2.1: the new guidelines explained](https://blog.prototypr.io/the-new-guidelines-in-wcag-2-1-explained-c26e62b196f2?gi=7a52e73fd75c) from Prototypr.io
* [WCAG 2.2: what changes and how does it impact users?](https://makeitfable.com/article/wcag-2-2/) by Kate Kalcevich
* [WCAG 3.0: what is it and how does it differ from WCAG 2.x?](https://myaccessible.website/accessibility-expert/ag-3.0) from My Accessible Website
* [We need to talk about WCAG](https://level-level.com/blog/we-need-to-talk-about-wcag/) by Rian Rietveld
