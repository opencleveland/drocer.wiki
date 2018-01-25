# City Council Records 

**Summary**

A searchable Record of The City Council Records 

Presentation by [Eamon Johnson](/ep/profile/vfXoi1iZI16) - giving an overview of the project

[](https://docs.google.com/presentation/d/1bWo-yJD3pR07EaR75p-ksKdHUyiPcyAmGf3h7L9i4Ps/edit)https://docs.google.com/presentation/d/1bWo-yJD3pR07EaR75p-ksKdHUyiPcyAmGf3h7L9i4Ps/edit

**Tool Type**

_Is this a Government Tool, a Citizen Tool, a Collaboration Tool?_

A government and Citizen tool. 

**History and Context**

The  Cleveland City Council, the legislative body of Cleveland, meets weekly. A record of the meeting includes proposals and votes of legislation,  bid announcements for city contracts, Public Notices, Board of Zoning Appeals, 

This record, named **The City Record**,  [](http://clevelandcitycouncil.org/the-city-record/)[http://clevelandcitycouncil.org/the-city-record/](http://clevelandcitycouncil.org/the-city-record/), is only available as a PDF. 

*

**Core Team**

_Who are the core team members, their roles, and contact information?_

(Will Skora; [Eamon Johnson](/ep/profile/vfXoi1iZI16) ; Andrew Plumb-Larrick; [Meaghan Fenelon](/ep/profile/v2EtaTMmSID) ; [Anastasia Diamond-Ortiz](/ep/profile/AFaNGOIEIWZ) )

_<u>Can't make Wednesday meetings ? Keep up to date with information through slack; </u>_

_<u>Request an invite to our slack channel, by email opencleveland@gmail.com .  </u>_

**Primary Stakeholders**

_Who are the primary stakeholders in this project? Who is invested in its success?_

City of Cleveland City Council recorder; Cleveland Public Library and its Public Administration Library; 

City Councilmen's Assistants;  

Martin Hauserman, Chief City Archivist; Veronica Pierce, Deputy City Archivist 

**Primary User Stories**

_What needs does this project address, for each stakeholder,  i.e “As a rider of the bus, I need to know when the bus will be at my stop”_

City employees trying to find when a piece of legislation was passed (E.G.  Tony Stella, 2015-04-06, mentioning how he had to go back to old  cleveland.com articles, to find out the date when LGBT-friendly legislation was passed. Then he searched each pdf, one at a time around that date for LGBT terms. 

Journalists: (from NIck Castele, WCPN) "And I don't need it super often, but every couple weeks when I do a city council story I'll try to read through City Record stuff. And mostly what I'm interested in is following legislation, searching by keyword or ordinance number When it was introduced, who voted on it, what's the language, that kind of thing."

The city law clerks  

CPL History and Public Administration Library

(possible ones: concerned residents, stakeholders interested in what legislation is happening in their neighborhoods; historians, academics; 

**Goals and Outcomes**

_What are the desired outcomes and how will you measure them this project? , i.e. ‘100 downloads of the app in the first month’, ‘Improve access to transit data’, etc.  A summary may also be added_

*   Structured data extraction for dates, people, parcels, locations, roles/committees , and legislation described in semi-structured / unstructured text of council records
*    scheduled refresh component to fetch latest record from city council site and initiate extraction
*   Browse interface for structured data
*   Search interface of full text search, linked to structured data

**Resources Needed / How You Can Help**

_What are the  technical, financial, and human resources needed, i.e. ‘a Rails instance’, ‘20 pieces of foamcore’, ‘someone with JavaScript skills’, etc._

*   Data extraction will require developers to implement components in Python

        *   text extractor
    *   sectionizer
    *   hyphenation remover
    *   council member identifier
    *   ordinance / resolution extractor
    *   PPN identifier

*   Front end (browse and search interface) will require HTML/CSS/JS
*   Development of schema and gold standard for testing will require knowledge of data and subject matter (City Council Legislation, City Legal Code) 
*   Simple tasks that anyone can tackle, regardless of technical skills; 

        *      Read over several PDFs to find some common language/patterns; 
    *    Identify incorrect OCR/incorrect text extractions 

Identify a couple small use cases that we could use for an initial prototype that we'd present to CPL, the clerk, to ensure that we're following use cases. 

**Potential Blockers**

_What are the possible problems, issues, and blockers, i.e. “The city data portal does not have the data we will need”_

TODO:

When will city council move to legistar? 

**References**

_Any references, data sources, articles, additional documents, etc._

Similar projects and resources:  

[](https://talk.beta.nyc/c/working-groups/city-record-online)[https://talk.beta.nyc/c/working-groups/city-record-online](https://talk.beta.nyc/c/working-groups/city-record-online)

**Schema: **

One possible schema to use is developed by Open Civic Data  - [](http://docs.opencivicdata.org/en/latest/data/bill.html)http://docs.opencivicdata.org/en/latest/data/bill.html

However, the project lost most of its funding and momentum when Sunlight withdrew

It's still being supported but it's 

A good way to get in touch with them is through: [](https://groups.google.com/forum/#)https://groups.google.com/forum/#!forum/open-civic-data

This data is then collected daily using the [Open Civic Data](http://opencivicdata.org/about/) standard and platform

[](http://www.akomantoso.org/)http://www.akomantoso.org/


**Other: **

councilmatic.org  - project done in a few cities 


[](https://github.com/datamade/parserator)https://github.com/datamade/parserator[  ](https://github.com/datamade/parserator)

*   this trains to parse data, over time; 

**Formatting: **

(see https://github.com/opencleveland/drocer/blob/master/city-record-contents-formatting.md

**REALLY VALUABLE** [Comments from Cleveland Public Administration Librarians on searching City Record](/Li35WyhEFAF)

(developed by NYCBETA's efforts - [](https://docs.google.com/document/d/1USFMTHfrmBzDvNW08b2f6osyl9I375d7h47uGcvxXjY/edit)https://docs.google.com/document/d/1USFMTHfrmBzDvNW08b2f6osyl9I375d7h47uGcvxXjY/edit[ ](https://docs.google.com/document/d/1USFMTHfrmBzDvNW08b2f6osyl9I375d7h47uGcvxXjY/edit)


===============================

(Additional info that I'm coming across, all my interpretation, correct them if you ): 

Ordinances: 

Resolutions: they do not have any legal binding, 

They are not laws. They're used to express the opinions of Council members and 

======

For microfilms: 

3RD floor - public library (main building)

about 1-2 reel of microfilm for each year; about 1 hour to scan each reel (automated); software used @CPL (3rd floor) can output in TIFF/ TIFF LZW/ pdf / pdf grayscale/ JPEG with varying levels of compression; for reference: JPG images from June-Dec. 1995 total 5GB; raw) (will skora has these files) 

======

2016.07.27

so, parsing the text according to a couple types of schemas/methods/classifications based on what designation 

[](http://www.cleveland.com/cityhall/index.ssf/2014/06/is_cleveland_city_council_wise.html)http://www.cleveland.com/cityhall/index.ssf/2014/06/is_cleveland_city_council_wise.html