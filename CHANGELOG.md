# ChangeLog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.0] - 2026-11-30

### Added

- Added section 5.2.4 for Sprint 4 with the Sprint Planning 4, its goal, the committed stories for Identity and Access Management and email notifications, and the new stories in the backlog.
- Added the Sprint Backlog 4, with the 16 completed tasks and their hours.
- Added the Sprint 4 development evidence with its 136 commits across the services, the application and the Landing Page.
- Added the Sprint 4 execution evidence with captures of sign-in, sign-up, the operational overview of each organization and the account menu.
- Added the Sprint 4 services documentation with the IAM endpoints, their Scalar captures and checks against the deployed service.
- Added the Sprint 4 deployment evidence with the releases of the services, the application and the Landing Page, and the AWS deployments of the application on Amplify and of the services on Amazon ECS.
- Added the Sprint 4 team collaboration insights with the commits per member and repository, a chart and the GitHub contributor analytics.
- Added the segment 1 validation interview with Diego López and the segment 2 validation interview conducted by Darnell Cuba with Joaquín Fierro to section 5.3.2, with the captures of the interviews with Wilson Zapata and Otto Cuba.
- Added the TB2 entries of the Student Outcome and the TB2 subsection of the Project Report Collaboration Insights.
- Completed section 5.4 Video About-the-Product and the Video About-the-Team section with their summary, sequence of sections with start times, a representative frame and the links to the published and embedded versions.
- Added the PDF of the report, `report.pdf`, to the repository.

### Changed

- Rewrote the heuristic evaluation of section 5.3.3 in the format of the statement, with the evaluated and excluded tasks, the severity scale, the summary table and the description of each problem.
- Brought the conclusions up to the close of TB2, with the Sprint 4 results, the validation evidence of each hypothesis and the reordered roadmap.
- The PDF build optimizes the embedded images and limits them to 200 dpi, which reduces the PDF from 87 MB to 24 MB without visible loss of quality.

### Fixed

- Fixed the Sprint 4 entries of the table of contents.
- Replaced five commit links of the Inventory services evidence that pointed to the history of `hostera-platform` before it was rewritten.
- Cited in the text every reference of the bibliography that had no in-text citation.
- Moved the validation interview with Otto Cuba to segment 1 and aligned the age and district of Wilson Zapata with the needfinding record.
- Renumbered the validation and video figures, which repeated the numbers 5.58 and 5.71.
- Kept short table rows on a single page of the PDF.

## [0.8.0] - 2026-11-13

### Added

- Added the Validation Interviews section with the interview design, the tasks given to each segment, the records of the interviews with Wilson Zapata and Otto Cuba, and the heuristic evaluation of the product.
- Added the Video About-the-Product section with the link to the video of the integrated product.
- Added sections 5.3 and 5.4 to the table of contents.

## [0.7.1] - 2026-11-13

### Fixed

- Kept every table of the PDF inside the page margins: the Markdown tables get column widths from their content and break long paths, branch names and identifiers, tables with five or more columns use a smaller font, the Sprint Backlog tables have fixed column widths, and code blocks wrap their long lines.

## [0.7.0] - 2026-11-13

### Added

- Added the AV2 entries of the report version history, the Project Report Collaboration Insights, with the commits of each member and the commit history of `develop`, and the Student Outcome of the other four members.
- Added the team collaboration insights of the Sprint 3: the commits of each member in the three repositories, a chart by member and repository, and the GitHub contributor analytics of the services, the application and the landing page.
- Added the deployment evidence of the Sprint 3: the RESTful Web Services on Render with their Aiven for MySQL database, the Frontend Web Application `v2.0.0` on Firebase Hosting and the Landing Page `v3.0.0` on GitHub Pages, with six screenshots.
- Added the Rooms, Bookings, access events and Overview endpoints to the services documentation of the Sprint 3, with nine screenshots of the API reference published in Scalar.
- Added the execution evidence of Bookings, Rooms, Overview and access events in the Sprint 3, with six screenshots of the application deployed on Firebase Hosting and served by the RESTful Web Services on Render.
- Added the development evidence of the shared foundation, Rooms, Bookings, access events, Overview, the integration with the application and the versions 1.0.0 and 2.0.0 in the Sprint 3: the 295 commits of eleven branches with their content, leader and period.
- Added the Access Control, rate plan and property evidence of the Sprint 3 in the development, execution and services documentation sections: the 50 commits of five branches, the credential, staff member and property endpoints, and screenshots of the deployed application and API reference.
- Added the AV2 entries of José Santana in the Student Outcome section.
- Added the Inventory evidence of the Sprint 3 in the development, execution and services documentation sections: the 67 commits of its three branches, the Inventory endpoints and the screenshots of the application and of Scalar on MySQL.

### Changed

- Rewrote the actions of the Student Outcome for AV1, TB1 and AV2 around the criteria of ABET Student Outcome 5, and gave each member their own conclusions for each delivery, in the same structure as the actions.
- Brought the conclusions, the hypotheses status and the roadmap up to the close of AV2, linked the RESTful Web Services in the annexes, numbered the chapter 5 figures in order of appearance and dated the cover November 2026.
- Marked the tasks of TS004 to TS010, TS015 and TS017 as done in the Sprint Backlog 3 and named who completed the shared tasks.
- Marked the tasks TS011-T1 to TS011-T4 and TS014-T1 to TS014-T5 as done in the Sprint Backlog 3, naming who completed each one, and recorded that Mateo Condori led the Rooms aspect.
- Marked the Inventory tasks TS012-T1 to TS012-T3, TS013-T1 and TS013-T2 as done in the Sprint Backlog 3.

## [0.6.1] - 2026-10-28

### Fixed

- Listed version 0.6.0 first in the report version history, which is ordered from newest to oldest.

## [0.6.0] - 2026-10-28

### Added

- Added the Sprint 3 section with the Sprint Planning 3, the Aspect Leaders and Collaborators matrix and the Sprint Backlog 3, which splits 12 technical stories (62 story points) into 34 tasks of 4 to 8 hours.
- Added TS018 (booking confirmation emails through Twilio SendGrid) to the technical stories and the Product Backlog.

### Changed

- Updated the technical story count in the conclusions and documented the Web Services with OpenAPI through Scalar.

## [0.5.2] - 2026-10-27

### Changed

- Replaced the Design-Level EventStorming figure with the Miro board that uses the Booking term in its bounded contexts, commands, read models, rules, events and aggregates, exported on a white background, and renamed the Bookings & Stays frames in section 4.6.1.

## [0.5.1] - 2026-10-27

### Changed

- Used the Booking term in the Big Picture EventStorming board (lifecycle header, created, confirmed, modified and cancelled events, and the booking sources hotspot) and removed the note that explained the Reservation term of the board.
- Replaced the stage 2 Big Picture EventStorming capture with the Miro board that uses the Booking term, and linked the Miro board from section 2.4.

## [0.5.0] - 2026-10-22

### Added

- Added the Hostera, Nexus PMS, OkFac and SysHotel logos to the header of the competitive analysis landscape.

### Changed

- Pointed the landing page links to the renamed `hostera-landing-page` repository and GitHub Pages site, and added the 0.5.0 entry to the version history.
- Aligned the web application title in the SEO metadata with the title the application sets.
- Used the Booking term of the ubiquitous language in the labeling, searching and navigation systems, the user goals of the wireflows and user flows, the prototype description and the EventStorming events and aggregates, with a note where the figures still show Reservation.
- Noted in the Sprint 1 backlog, plan figure, leadership matrix and student outcome that the Free plan was replaced by Starter in the landing page `v0.3.0`.
- Split the Sprint 2 backlog into tasks of 4 to 8 hours mapped to the frontend components, with the owner of each task taken from the repository history.
- Counted the release commit of `v0.4.0` in the TB1 collaboration insights and their chart, and listed the landing page tags up to `v0.5.0` in the source code management section.
- Proofread every chapter, the cover, the version history, the conclusions and the references: corrected agreement, misused gerunds, accents and a sentence without a verb, used the Booking term in the ubiquitous language definitions, the user stories and the code examples, and renamed the version history section as the project statement requires.
- Used one format across the report for amounts (`S/ 39`, `USD 1500`), percentages (`90 %`), the gender of Landing Page and RESTful API, `periodo` and words with the `multi` prefix.

## [0.4.0] - 2026-10-06

### Added

- Added the complementary form interviews, a single interview analysis per segment with percentages and traceable sources, and charts of the respondents' technology profile, incident frequency and capability priority.
- Added the persona traceability table and a single user task matrix for both personas.
- Added the Sprint 2 section with the planning, leadership matrix, backlog, development, execution, services documentation, deployment and collaboration evidence of the first frontend version and the landing page `v0.4.0`.
- Added the TB1 version history entry, the TB1 project report collaboration insights and the TB1 student outcome actions and conclusions.
- Added class diagrams per bounded context with C# conventions and a MySQL database diagram per bounded context, written as Mermaid code in `docs/diagrams`.
- Added the domain terms used by the event storming and the application to the ubiquitous language.
- Added the description of the big picture flows, pivotal events and hotspots, and of each design-level event storming frame.

### Changed

- Rewrote the Lean UX problem statement, assumptions and hypotheses on interview evidence and updated the Lean UX canvas to its second iteration.
- Grounded the 5W2H analysis on the interview evidence and sized the problem in hours, incident frequency, market size and willingness to pay.
- Rewrote the landing page and operational user stories without interface wording and reordered the product backlog.
- Corrected the interview records and their segment assignment, and defined the segment 2 criterion.
- Replaced the C4 model with the views of the current frontend.
- Completed the development environment, source code management and deployment configuration sections, and aligned them with the deployed products.
- Matched the published pricing in the competitor analysis and the landing page metadata in the information architecture.
- Rewrote the conclusions by product lifecycle stage and formatted the bibliography in APA style.
- Renamed the chapter 2 images to kebab-case.
- Replaced the two impact maps with a single map for both segments and renumbered the chapter 3 figures.
- Added the Sprint 2 navigation video, the big picture stages and the links to the form response sheets.
- Completed the Sprint 2 planning data and task estimates, used the booking term in the technical stories and referenced Figma as the design tool.

### Removed

- Removed the empty sections reserved for later deliveries.
- Removed the draft note from the big picture board and the replaced class and database images.

## [0.3.0] - 2026-09-17

### Added

- Added the Project Report Collaboration Insights section for AV1, including the project repository link, the collaborative-work description, and GitHub evidence.
- Added the GitHub Contributors and commit-history screenshots used as collaboration evidence for the report.

### Changed

- Updated the collaboration section to reference the `v0.3.0` release and the renamed GitHub repository.

## [0.2.0] - 2026-09-17

### Added

- Added the Hostera project documentation for the solution profile, target segments, competitor analysis, interviews, personas, empathy maps, user journeys, Big Picture EventStorming, and impact mapping.
- Added landing-page, web-application, and RESTful Web Service user stories, product-backlog evidence, and general epic scenarios.
- Added the Hostera design system, information architecture, wireframes, wireflows, mock-ups, user flows, and responsive interaction guidelines.
- Added software architecture artifacts, including context, container, component, class, and database diagrams, together with the Structurizr DSL source.
- Added Software Configuration Management documentation covering the toolset, Git Flow source-code management, and source-code style conventions.
- Added Sprint 1 planning, leadership, backlog, development, execution, deployment, services scope, and collaboration evidence.
- Added GitHub Pages deployment evidence, repository collaboration analytics, landing-page implementation evidence, conclusions, roadmap recommendations, AV1 Student Outcome evidence, completed team profiles, and report annexes.
- Added the chapter assets required to support the new report sections and figures.

### Changed

- Expanded the report from the initial scaffold into the cumulative Hostera project report and updated its table of contents, version history, and section structure.
- Updated the report cover, figure numbering, table formatting, labels, interview details, impact-mapping content, and database-design presentation.
- Documented the Sprint 1 Landing Page implementation and its publication from `main` through GitHub Pages.

### Fixed

- Fixed missing EventStorming section numbering, the US003 independent-hotel pathway description, and table-formatting issues.
- Fixed report presentation inconsistencies in figure captions, image references, and section formatting.

## [0.1.1] - 2026-09-03

### Added

- Added repository documentation with installation and PDF-generation instructions.
- Added the PDF build script and its rendering stylesheet.
- Added the MIT license.

### Changed

- Updated the report cover and version-history layout for PDF output.
- Configured the PDF workflow to preserve images from the `assets/` directory.

### Fixed

- Fixed profile-image sizing inside report tables.
- Fixed table borders and PDF page layout.

## [0.1.0] - 2026-09-03

### Added

- Added the initial course report scaffold for the Hostera project.
- Added the UPC logo used on the report cover.
- Added Joaquin Cuba's profile image for the team member profiles section.
- Added the Grafo Verde startup description and the Hostera solution overview.

### Changed

- None
