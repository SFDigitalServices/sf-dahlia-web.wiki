## Preference Refactor / Multi-family Short Form
Coordinated deploy with Salesforce

**Date:** Week of Sept 11th

**Release Testing Environment:** https://dahlia-full.herokuapp.com

**Git Branch:** `master`

**Features:** see below

- Listings
  - Features/rework lottery results [#128698459](https://www.pivotaltracker.com/story/show/128698459) (#696)
  - Features/Adds more info links to preference screens [#141440837](https://www.pivotaltracker.com/story/show/141440837)
 (#717)
  - Features/Each listing preference can have a PDF URL [#147453601](https://www.pivotaltracker.com/story/show/147453601) (#808)
  - Features/Update lottery pdf url logic [#149973165](https://www.pivotaltracker.com/story/show/149973165) (#854)
- Applications
  - Navigation Updates [#136989255](https://www.pivotaltracker.com/story/show/136989255) (#648)
  - Features/Community Building Question [#136989917](https://www.pivotaltracker.com/story/show/136989917) (#673) and [#142607725](https://www.pivotaltracker.com/story/show/142607725) (#742)
  - Features/You/Household Error for Senior Buildings [#136991865](https://www.pivotaltracker.com/story/show/136991865) (689)
  - Features/Monthly Rent [#136990689](https://www.pivotaltracker.com/story/show/136990689) (#680)
  - Features/Reserved unit questions [#136992131](https://www.pivotaltracker.com/story/show/136992131) (#683)
  - Features/Priority unit ADA question [#136992567](https://www.pivotaltracker.com/story/show/136992567) (#686)
  - Features/Dynamically change plural to singular [#136990503](https://www.pivotaltracker.com/story/show/136990503) (#707)
  - Features/Review Screen adds Household Details [#136993539](https://www.pivotaltracker.com/story/show/136993539) (#692)
- Application Preferences
  - Features/Preference refactor [#130778935](https://www.pivotaltracker.com/story/show/130778935) (#691)
  - Features/Household Preference Qualification Questions [#136990399](https://www.pivotaltracker.com/story/show/136990399) (#674)
  - Features/Assisted Housing Preference [#136990983](https://www.pivotaltracker.com/story/show/136990983) (#698)
  - Features/Rent Burden Preference > Single Address > Single Applicant [#136991261](https://www.pivotaltracker.com/story/show/136991261)
  - Features/Rent Burden Preference > Single Address > Multiple Household Members [#141823547](https://www.pivotaltracker.com/story/show/141823547)
  - Features/Rent Burden Preference > Multiple Addresses Dashboard [#141737079](https://www.pivotaltracker.com/story/show/141737079)
  - Features/Rent Burden Preference > Multiple Address Subpages [#141881855](https://www.pivotaltracker.com/story/show/141881855) (#713)
  - Features/Rent Burden Preference > Error and Dashboard States [#141737051](https://www.pivotaltracker.com/story/show/141737051) (#714)
  - Bugs/Improved error states for preference pages [#144549831](https://www.pivotaltracker.com/story/show/144549831) (#728)
  - Features/Changing address requires user to reclaim preferences [#138866815](https://www.pivotaltracker.com/story/show/138866815) (#755)
  - Features/Dynamic preferences without proof [#133548407](https://www.pivotaltracker.com/story/show/133548407) and [#148849677](https://www.pivotaltracker.com/story/show/148849677) (#799)
  - Features/NRHP copy proof to Live/Work [#146338037](https://www.pivotaltracker.com/story/show/146338037) (#819)
  - Features/Save type of proof on preference object [#149858569](https://www.pivotaltracker.com/story/show/149858569) (#832)
  - Features/ADHP Preference [#142410161](https://www.pivotaltracker.com/story/show/142410161) (#726)
  - Review Screen changes for new Preferences [#140887967](https://www.pivotaltracker.com/story/show/140887967) (#720)
  - Features/Mobile short form nav bar [#121621661](https://www.pivotaltracker.com/story/show/121621661) (#861)
  - Features/Multifamily Application Saves New Data [#142608285](https://www.pivotaltracker.com/story/show/142608285) (#747)
  - Features/API Integration - Refactor saving proof of preference file attachments [#143065433](https://www.pivotaltracker.com/story/show/143065433) (#744)
- Multifamily Autofill
  - Features/Reset preferences and preference related questions [#141361685](https://www.pivotaltracker.com/story/show/141361685) (#772)
  - Features/Clear community screening question [#144407791](https://www.pivotaltracker.com/story/show/144407791) (#772)
  - Features/Reserved and priority questions are autofilled (Developmental Disabilities/Veteran/ADA) [#141277359](https://www.pivotaltracker.com/story/show/141277359) (#772)
- Chores
  - Chores/Translated singular/plural dynamic rendering [#144724381](https://www.pivotaltracker.com/story/show/144724381)
 (#743)
  - Chores/Change neighborhood match field name [#147354805](https://www.pivotaltracker.com/story/show/147354805) (#790)
  - Chores/Keep preference ids for application preferences [#147356295](https://www.pivotaltracker.com/story/show/147356295) and [#148628153](https://www.pivotaltracker.com/story/show/148628153) (#792)
  - Chores/Run multifamily tests against full [#150576087](https://www.pivotaltracker.com/story/show/150576087) (#859)


----OLD------


Preference refactor features
- Listing Preference details on each listing details page [#128541955](https://www.pivotaltracker.com/story/show/128541955)
- Change short-form to dynamically show preference questions based on Salesforce API listing preferences [#130778859](https://www.pivotaltracker.com/story/show/130778859)
- Update how draft and review applications repopulate with new preferences structure [#130778971](https://www.pivotaltracker.com/story/show/130778971)
- Rework lottery results modal to account for different prefs in different order [#128698459](https://www.pivotaltracker.com/story/show/128698459)
- Get preference PDF URL from Listing Preference [#146942095] (https://www.pivotaltracker.com/story/show/146942095)

Multi-family short form features

- Assisted Housing Preference [#136990983](https://www.pivotaltracker.com/story/show/136990983)
- [API Integration] Record Type is saved to short form application [#144462253](https://www.pivotaltracker.com/story/show/144462253)

Autofill
 - Clear community screening question [#144407791](https://www.pivotaltracker.com/story/show/144407791)
 - Multifamily Autofill (Epic) [#772](https://github.com/Exygy/sf-dahlia-web/pull/772) (includes autofill support for MF fields, e.g. ADA Priorities, Veteran/Disabled, public housing / rent Q's. Autofilled answers should be cleared out if not relevant for the listing)

Bugfixes
 - Community Screening answer can be bypassed by using a direct URL [#145653375](https://www.pivotaltracker.com/story/show/145653375)

## Multilingual Release

**Date:** As soon as Spanish translations are complete. May be released with multifamily if translations are ready. Additional translations will be released as soon as they are complete.

**Release Testing Environment:** https://dahlia-full.herokuapp.com

**Git Branch:** `multilingual`

**Features:** see below

- Save Application Language to Salesforce [#143592575](https://www.pivotaltracker.com/story/show/143592575)
- Get Started Page and Translation Setup [#141274609](https://www.pivotaltracker.com/story/show/141274609)
- In Application Language switcher [#141275029](https://www.pivotaltracker.com/story/show/141275029)
- Non-Latin character input error [#143664229](https://www.pivotaltracker.com/story/show/143664229)
- Redirect to english pages when translation is not yet available [#143604927](https://www.pivotaltracker.com/story/show/143604927)
- Translate browser warnings [#142184025](https://www.pivotaltracker.com/story/show/142184025)
- Confirmation Emails in Multiple Languages [#141275793](https://www.pivotaltracker.com/story/show/141275793)
- Chinese Language Updates [#141275571](https://www.pivotaltracker.com/story/show/141275571)
- Alternative language links in <head> [#143596467](https://www.pivotaltracker.com/story/show/143596467)
- Translate non-applications pages using Google Translate [#145890855](https://www.pivotaltracker.com/story/show/145890855)

Multilingual chores

- Finish refactor of Short Form translations to include repeater fields and dynamic options (including dropdown options in demographic survey) [#120224485](https://www.pivotaltracker.com/story/show/120224485)
- Change URLs in Google Analytics to allow for Multilingual URLS [#144000241](https://www.pivotaltracker.com/story/show/144000241)


