# Membership System Requirements

## Just a starting point
Obviously, this is just a draft. But, sometimes, I think it's easier to work with an imperfect start than a blank page, so here I propose my imperfect start. :-)

Some of these functions wouldn't be needed for a minimum-viabel project, but they could give us a roadmap of where we want to go.

## Another thing
I've never tried to write a spec document, but I found this wiki page that gave me a few ideas: https://en.wikipedia.org/wiki/Non-functional_requirement

## Proposed core functions
1. Allow people to check in who have not yet become official makers / not had their library card verified? (This would be roughly equivalent to the sign-in sheet on the clipboard for people who don't want to become makers)
1. Present waiver and policy documents electronically, and have patrons sign them electronically every time they sign in to the space (per Liz)
    * Optional but nice: Allow parents/guardians to sign waivers on behalf of multiple kids at once, instead of having to go through the process each time
    * (Not sure what requirements there are for electronic acceptance of terms to be proven in court of law, if needed; we might want to check with Board of Trustees before we eliminate paper waivers)
    * It'd nice if Liz/other authorized end users could add/delete/update these sorts of documents when things get revised in the future, and we may need to keep track of which version a particular patron agreed to on a particular date...
1. Maintain a list of makers who have signed up to use the space, and whether or not they have signed a liability release form or presented a library card
2. Keep track of which makers have been trained or certified to use which equipment (ie, took laser cutter: class and has made N supervised cuts)
3. Keep track of which makers (volunteers?) are also allowed to modify the training/certification and/or liabiity release status of other makers, and allow those makers to do so
5. ?? Log usage of laser cutter and 3D printer to replace paper-based log sheets?

## Proposed non-core requirements
1. Cannot be fragile--Liz, Caitlin should be able to fix it if it breaks, even if the original developers have gotten hit by a bus or moved away/whatever
1. Keep a viable data backup in case system goes down
1. Print (to PDF?) and/or export (to CSV) a nice, human-readable output of data for reporting purposes, to forward to library, etc?
    * Liz wants something that will go into Excel
1. User interface should be as simple as possible
1. The user interface should meet accessibility standards
1. Comply with WFPL policies on patron privacy, record/data retention, compliance with law enforcement subpeonas, etc. I'm thinking of PATRIOT act stuff here
    * WFPL privacy policy: http://www.watertownlib.org/197/Privacy-Policy
    * Minuteman Library Network: http://www.mln.lib.ma.us/about/privacy.htm
    * American Library Association: http://www.ala.org/advocacy/privacy/toolkit/policy
1. Comply with any requirements necessary for outside parties to trust our data (ie, when applying for grants/etc, what do we need to do so that our records will be as trusted as a physical, written sign-in sheet with lots of people's handwriting? Is there anything special we need?)


## Technical Architecture
1. Data Storage - Could a relational database using SQL be used? (Probably. SQLite, MySQL, or PostgreSQL are all great options.)
2. User Interface(s) - A web-based application for use in desktop browsers?  Is this accessible within HATCH only or over the open Internet?
    * I think web interface is probably easiest so it's not tied to a physical machine. We could use a laptop if the dedicated tablet/whatever fails. We could host the website locally on a Raspberry Pi or use a cloud hosting service ---Brandon
3. Programming Language - What language should the team use to construct the app? Python, Ruby, Java, Go, Angular5/TypeScript, *JS?