This section is for documenting business rules that are defined by the city and SME. This section can be further organized into subpages as more information is added to it.

# Short Form Application

## Geocoding and Boundary Matching

The geocoding and boundary matching process is a two-step process that is applied to some addresses entered into short form applications.

Rules for entire process:

- Primary applicant addresses and household member addresses should be put through the geocoding and boundary matching process.
- Alternate contact addresses should not be put through the geocoding and boundary matching process at all.

Rules for step #1, geocoding:
- All primary applicant addresses and household member addresses should go through the first step of the process, which is being geocoded.

Rules for step #2, boundary matching: 
- If the application listing has neither the ADHP preference nor the NRHP preference, then the address should not be put through the second step boundary matching process after it is geocoded. Its `boundary_match` value should be set to nil.
- If the listing has the ADHP preference, it should be put through the boundary matching process. The boundary matching process should use the string `ADHP` as the project ID.
- If the listing has the NRHP preference, it should be put through the boundary matching process. If it does not have the ADHP preference as well, then the boundary matching process should use the string `ADHP` as the project ID.
- If the listing has both the ADHP and the NRHP preference, it should be put through the boundary matching process. [Current rule implemented in app as of 05/01/18 but not confirmed by city: Match the address only against the ADHP boundary and return that result. Do not match against the project ID boundary.]