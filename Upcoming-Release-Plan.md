## Sprint 45 Release

Date: Week of Aug 28th

Release Testing Environment: https://dahlia-exygy.herokuapp.com/

Git Branch: master

Features: see release notes https://github.com/Exygy/sf-dahlia-web/wiki

## Preference Refactor / Multi-family Short Form
Coordinated deploy with Salesforce

Date: Week of Sept 11th

Release Testing Environment: https://dahlia-full.herokuapp.com

Git Branch: multifamily

Features: see below

Preference refactor features
- Listing Preference details on each listing details page [#128541955](https://www.pivotaltracker.com/story/show/128541955)
- Change short-form to dynamically show preference questions based on Salesforce API listing preferences [#130778859](https://www.pivotaltracker.com/story/show/130778859)
- Update how draft and review applications repopulate with new preferences structure [#130778971](https://www.pivotaltracker.com/story/show/130778971)
- Change short-form submit to submit with new JSON model for preference refactor [#130778935](https://www.pivotaltracker.com/story/show/130778935)
- Refactor saving proof of preference file attachments [#143065433](https://www.pivotaltracker.com/story/show/143065433)
- Rework lottery results modal to account for different prefs in different order [#128698459](https://www.pivotaltracker.com/story/show/128698459)
- Get preference PDF URL from Listing Preference [#146942095] (https://www.pivotaltracker.com/story/show/146942095)

Multi-family short form features

- Navigation Updates [#136989255](https://www.pivotaltracker.com/story/show/136989255)
- Community Building Question [#136989917](https://www.pivotaltracker.com/story/show/136989917) and [#142607725](https://www.pivotaltracker.com/story/show/142607725)
- Household Preference Qualification Questions [#136990399](https://www.pivotaltracker.com/story/show/136990399)
- Priority unit ADA question [#136992567](https://www.pivotaltracker.com/story/show/136992567)
- You/Household Error for Senior Buildings [#136991865](https://www.pivotaltracker.com/story/show/136991865)
- Reserved unit questions [#136992131](https://www.pivotaltracker.com/story/show/136992131)
- Monthly Rent [#136990689](https://www.pivotaltracker.com/story/show/136990689)
- Review Screen adds Household Details [#136993539](https://www.pivotaltracker.com/story/show/136993539)
- Assisted Housing Preference [#136990983](https://www.pivotaltracker.com/story/show/136990983)
- Multifamily Application: Rent Burden Preference > Single Address > Single Applicant [#136991261](https://www.pivotaltracker.com/story/show/136991261)
- Multifamily Application: Dynamically change plural to singular [#136990503](https://www.pivotaltracker.com/story/show/136990503)
- Rent Burden Preference > Multiple Addresses Dashboard [#141737079](https://www.pivotaltracker.com/story/show/141737079)
- Rent Burden Preference > Multiple Address Subpages [#141881855](https://www.pivotaltracker.com/story/show/141881855)
- Rent Burden Preference > Error and Dashboard States [#141737051](https://www.pivotaltracker.com/story/show/141737051)
- Rent Burden Preference > Single Address > Multiple Household Members [#141823547](https://www.pivotaltracker.com/story/show/141823547)
- Review Screen changes for new Preferences [#140887967](https://www.pivotaltracker.com/story/show/140887967)
- [API Integration] Record Type is saved to short form application [#144462253](https://www.pivotaltracker.com/story/show/144462253)
- [API Integration] Multifamily Application Saves New Data [#142608285])https://www.pivotaltracker.com/story/show/142608285)
- Changing address requires user to reclaim preferences [#138866815](https://www.pivotaltracker.com/story/show/138866815)

Autofill
 - Clear community screening question [#144407791](https://www.pivotaltracker.com/story/show/144407791)
 - Multifamily Autofill (Epic) [#772](https://github.com/Exygy/sf-dahlia-web/pull/772) (includes autofill support for MF fields, e.g. ADA Priorities, Veteran/Disabled, public housing / rent Q's. Autofilled answers should be cleared out if not relevant for the listing)

Bugfixes
 - Community Screening answer can be bypassed by using a direct URL [#145653375](https://www.pivotaltracker.com/story/show/145653375)
## Multilingual Release
end of July, or when translations are ready, which ever comes last

If multi-family short form is ready, deploy multi-family short form and multilingual together
If multi-family short form is not ready, deploy multilingual by itself

Multilingual Release

Date: As soon as Spanish translations are complete. May be released with multifamily if translations are ready.

Release Testing Environment: https://dahlia-full.herokuapp.com

Git Branch: multilingual

Features: see below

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


