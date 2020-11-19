# Draft

Original links:
1. https://wiki.osgeo.org/wiki/Incubator_Application_Questionnaire
2. http://old.www.osgeo.org/incubator/process/application.html
  * Example https://trac.osgeo.org/osgeo/ticket/2268

[TODO] copy from OSGeoLive Overview move answers to questions for 2. & cleanup

## Questions from [1]

1. Please describe your Project.

  *  What is its name?
     * pgRouting
     * but the complete set of subproducts are:
       * pgRouting
       * pgRoutingLayer -- plugin for QGIS
       * osm2pgrouting  -- to install OSM data to the database
       * docker-pgrouting -- docker support for pgRouting & osm2pgrouting
       * workshop -- to be used with OSGeoLive with different FOSS4G locations
  *  What is the home page URL?
     * https://pgrouting.org/
  *  What does the application do and how does it add value to the GeoSpatial stack of software?
     * Implements Graph algorithms, started with the focus of routing, but currently does more, like flow analysis, graph contraction, etc.
     * Graph algorithms, normally attack problems without the (x,y) or (lat,lon) values, but with weight values of edges of a segment. This is a level of abstraction that allows geometry manipulations with out the geometry information.
  *  Does the application make use of OGC standards? Which standards? You may wish to add comments about how standards are used.
     * No it does not.
  *  What language(s) are used in this project? (C/Java/perl/etc)
     * C / C++ / SQL / python
  *  What is the dominant written language (i.e. English, French, Spanish, German, etc) of the core developers?
     * English
  *  What type of application does this project represent(client, server, standalone, library, etc.)
     * Library in form of PostgreSQL extension
     * Add on to QGIS
     * Conversion/loading of Geo-spacial data from Open Street Map to Postgres SQL
   * Please provide the name and email address of the principal Project Owner. Ref:Project_Graduation_Checklist#board.1
     * TODO
2. Do you anticipate your project will encounter issues addressing the criteria of the Project_Graduation_Checklist? Please explain what areas need to be addressed in order to meet this criteria.
  * No
4. Please describe any relationships to other open source projects. Ref: Project_Graduation_Checklist#Projects
  * PostGIS: A user of pgRouting depend on postGIS
5. Please describe any relationships with commercial companies or products. Ref: Project_Graduation_Checklist#open.2b
  * Has been mainly supported by GeoRepublic
6. Please describe the maturity and history of your project. For instance,
  *  How long has your project been producing stable releases?
     * 2013 was the first release that organized the code between many branches
     * 2015 started stable minor releases that reorganized and move the code from C++98 to C++11
       * Releasing every 6 months
  *  What is the origin of your project (commercial, experimental, thesis or other higher education, government, or some other source)?
  *  How many people actively contribute (code, documentation, other?) to the project at this time? Ref: Project_Graduation_Checklist#open.2b
  *  How many people have commit access to the source code repository? Ref: Project_Graduation_Checklist#open.2b
  *  Approximately how many users are currently using this project?
  *  What type of users does your project attract (government, commercial, hobby, academic research, etc. )?
14. Do you already have an OSGeo Mentor to guide you through the incubation process?

## Questions from [2]

1. Please provide the name and email address of the principal Project Owner.
2. Please provide the names and emails of co-project owners (if any).
3. Please provide the names, emails and entity affiliation of all official committers
4. Please describe your Project.
5. Why is hosting at OSGeo good for your project?
6. Type of application does this project represent(client, server, standalone, library, etc.):
7. Please describe any relationships to other open source projects.
8. Please describe any relationships with commercial companies or products.
9. Which open source license(s) will the source code be released under?
10. Is there already a beta or official release?
11. What is the origin of your project (commercial, experimental, thesis or other higher education, government, or some other source)?
12. Does the project support open standards? Which ones and to what extent? (OGC, w3c, ect.) Has the software been certified to any standard (CITE for example)? If not, is it the intention of the project owners to seek certification at some point?
13. Is the code free of patents, trademarks, and do you control the copyright?
14. How many people actively contribute (code, documentation, other?) to the project at this time?
15. How many people have commit access to the source code respository?
16. Approximately how many users are currently using this project?
17. What type of users does your project attract (government, commercial, hobby, academic research, etc. )?
18. If you do not intend to host any portion of this project using the OSGeo infrastructure, why should you be considered a member project of the OSGeo Foundation?
19. Does the project include an automated build and test?
20. What language(s) are used in this project? (C/Java/perl/etc)
21. What is the dominant written language (i.e. English, French, Spanish, German, etc) of the core developers?
22. What is the (estimated) size of a full release of this project? How many users do you expect to download the project when it is released? 
