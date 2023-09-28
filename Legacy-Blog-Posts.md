_Note: These posts were originally created at https://ratom.web.unc.edu/. They have been replicated here to ensure ongoing access._

**Latest release: libratom 0.6.0** (Originally published June 7, 2022)

We’ve recently released libratom 0.6.0. The major new features in this release include an updated database schema to store per-field email header metadata, and a modification to the ratom CLI to automatically parse out and validate all headers fields individually when run with the “-m” flag. This release also includes an update to ensure compatibility with spaCy 3.3, and various other dependency and security updates. Python 3.10 support (introduced in release 0.5.7) carries over.

**2022 Development Updates** (Originally published February 28, 2022)

Following the last stable release (0.5.5) of [libratom](https://pypi.org/project/libratom/0.5.5/) in December 2021, we’ve taken some time over the past two months to gather community feedback regarding features, performance, and use cases. As we refine our feature roadmap, we’ll soon be releasing an interim update that adds support for Python 3.10 and updates the default spaCy used to 3.2. Stay tuned!

**Latest release: libratom 0.5.4** (Originally published September 22, 2021)

We’ve recently released libratom 0.5.4, which includes testing to ensure compatibility with spaCy 3.1, along with various dependency updates. With this release, the libratom CI pipeline has now been rebuilt using GitHub Actions. Tested environments include Python 3.7, 3.8, and 3.9.

**Release news and updates through libratom 0.5.2** (Originally published May 28, 2021)

If you follow us on Twitter (@RATOM_Project) or GitHub (https://github.com/libratom), you may have seen a couple of months months back that we released libratom 0.5.0. This made spaCy 3.0 the default NLP platform for the tool, providing access to a range of new models for named entity recognition. This release also added official tested support for Python 3.9, and dropped official testing for Python 3.6 (although functionality should remain unaffected).

Recently, we’ve released libratom 0.5.2, a maintenance bump that updates some out-of-date dependencies (including those with security advisories) in the official release.

Our current testing indicates that at this stage the core library and support CLI tools are stable on all supported platforms, though we may explore additions to the schema as additional community requests come in. You can download the latest release on [PyPI](https://pypi.org/project/libratom/) or read detailed instructions on installation and usage on [GitHub](https://github.com/libratom/libratom).

**Registration open for RATOM Webinar: February 2021 Application and Development Updates** (Originally published February 10, 2021)

[[/images/posts/RATOM_Webinar-Flyer_2021-02-19-768x1024.png]]

The RATOM Project is hosting a webinar on February 19, 2021 at 11:00am EST. This is a free event focused on recent updates to the RATOM software and its applications for an array of email archiving tasks.

[Click here to register](https://forms.gle/CLKR8B5zkprz2wGQ9)

If you have any questions please feel free to [contact us](mailto:ratom@protonmail.com).

**RATOM Hackathon 2020: Email Processing Tools, Scripts, and Workflows for Archives** (Originally published October 28,2020)

[[/images/posts/ratom-bar-300x60.jpg]]

As the current iteration of the RATOM project is coming to a close, our team wanted to provide an opportunity to foster community engagement with the software and its surrounding work. During October 19-21, 2020, we [hosted a hackathon](https://ratom.web.unc.edu/ratom-hackathon-2020-details/) to encourage community members to explore the software across three lightly scheduled and loosely structured days. The intent was to dedicate time and digital space for participants to interact with RATOM amongst fellow archival workers and with the guidance of our team.

We provided recommended topics for those interested in the project, including CLI and scripting, the RATOM web tool, and workflow or prototype development. Work and discussions largely took place on designated Slack channels and during a check-in Zoom session. RATOM’s Technical Lead, Kam Woods, led the hackathon’s opening kick-off meeting and provided reference materials about the software, installations guides, and sample data sets for participants to use. RATOM Software Engineer Antoine de Torcy, Co-PI Camille Tyndall Watson, and Investigator Jamie Patrick-Burns worked with hackathon participants, fielding a range of software usability questions and providing firsthand technical and archival expertise.

The CLI and scripting channel saw consistent activity across all three days. Most discussions revolved around RATOM-specific capabilities, but general threads also featured remarks about, for example, the pros and cons of tools such as SQLite and DBeaver. Participants inquired into whether or not the email system type (Gmail, Microsoft, etc.) would be included in metadata outputs. Other participants identified the (in)accuracies of extracted entities through spaCy amongst various factors, such as third-party tagging, incomplete sentences, acronyms, etc. Individuals also introduced notions of speed differentials between older and newer email formats. Lengthier threads also parsed through issues of null headers resulting from notes and calendar data being extracted from the bodies of emails. Finally, workflow modifications were also suggested to the RATOM team. One participant specifically suggested a workflow for formatted JSON files to export EML files for other tasks like extracting, rendering, and indexing.

Beyond CLI and scripting, alternatives to access and delivery were considered in the context of fulfilling records requests. This included case-specific examples of current delivery means through FTP, hard drives, and public interfaces. Conversations also touched on levels of digital literacy and education as broader, yet necessary components of these workflows that could be examined and possibly integrated into future work. PDFs were brought up alongside Adobe’s redaction capabilities and the possibility of archiving to PDF, although the latter would require further development with the RATOM tool specifically. Closing remarks underscored the importance of understanding audience needs and how processes may need to function on a case-by-case basis depending on a number of researcher-related variables.

Collaborative troubleshooting with minor installation hurdles, Jupyter notebooks, mybinder, and XCode version compatibility occurred throughout the hackathon, as did conversations about a future version of the web tool that could be deployed to a local container. Although we did not intend to use the hackathon for beta testing, the RATOM team will be able to implement a number of changes based on participant feedback. General comments from participants indicated that existing documentation was, for the most part, easy to understand and libratom was simple to download. But we are working towards a number of documentation modifications after seeing the process of participants go through it individually. We also had build issues related to compatibility with XCode 12 on macOS, which have been resolved in a recent update to the codebase and are now tested automatically in our continuous integration workflow.

The RATOM team would like to note it was especially rewarding to see so many participants representing state or government archives during the hackathon. Although some identified themselves as “non-technical” people, it was exciting to see communities that are not typically part of these conversations engaging with the software and with broader discussions as they took place on Slack and Zoom.

You can learn more about the RATOM project [here](https://ratom.web.unc.edu/tools-and-code/), or you can follow our work on GitHub [here](https://github.com/libratom)

**Registration now open for the RATOM 2020 Hackathon!** (Originally published September 28, 2020)

Registration for the 2020 RATOM Hackathon is now open!

[Click here to register](https://ratom.web.unc.edu/ratom-hackathon-2020-details/)

Dates: October 19-21, 2020

This is a chance to get involved with other members of community working on email preservation, dig in to state-of-the-art open source tools, learn some new skills, or simply to explore a new problems space and get feedback in a friendly and inclusive environment.

The hackathon is a free virtual event, and is open to everyone. We’ve provided three suggested areas of interest in the registration to help bring together those interested in similar features, workflows, or automation tasks.

**Recently released: libratom 0.4.3** (Originally published August 2, 2020)

We’ve released libratom 0.4.3, which includes a new flag option (-m) for the entity and report CLI commands, allowing users to populate the message table of the sqlite3 database output with message bodies (stripped of markup and inline attachments) and headers. This option is intended to facilitate a broader range of dataset production workflows, particularly supporting downstream statistical content analysis and ML tasks.

This release also includes additional improvements to the feedback provided by existing commands, bug fixes, and dependency updates.

You can download this release on [PyPI](https://pypi.org/project/libratom/0.4.3/) or read detailed instructions on installation and usage on [GitHub](https://github.com/libratom/libratom).

**Recently released: libratom 0.4.1** (Originally published April 15, 2020)

We’ve released libratom 0.4.1, which introduces a new CLI command to allow users to batch export preselected messages from PST files using machine-generated JSON. This command is intended to complement the operation of our (in development – see the [ratom-deploy](https://github.com/StateArchivesOfNorthCarolina/ratom-deploy) repository on GitHub) web interface allowing collecting organizations to select, appraise, and export messages for delivery. More info coming soon!

This release also includes additional improvements to the feedback provided by existing commands, bug fixes, and dependency updates.

You can download this release on [PyPI](https://pypi.org/project/libratom/0.4.1/), or read detailed instructions on installation and usage on [GitHub](https://github.com/libratom/libratom).

**Recently released: libratom 0.3.0** (Originally published March 5, 2020)

We’ve released libratom 0.3.0, which introduces a new CLI command to inspect locally installed spaCy models and install specific versions of models as desired. This release includes additional minor bug fixes and dependency updates.

You can download this release on [PyPI](https://pypi.org/project/libratom/0.3.0/), or read detailed instructions on installation and usage on [GitHub](https://github.com/libratom/libratom).

**RATOM Activities in Review** (Originally published February 23, 2020)

You can track our development progress on GitHub – our core [email processing library and tools](https://github.com/libratom/libratom), our [Jupyter notebooks](https://github.com/libratom/ratom-notebooks), and our web-based selection and appraisal tool [deployment](https://github.com/StateArchivesOfNorthCarolina/ratom-deploy), [server](https://github.com/StateArchivesOfNorthCarolina/ratom-server), and [UI](https://github.com/StateArchivesOfNorthCarolina/ratom-web) repositories.

Community needs and workflows drive our development efforts, and we work with a wide range of practitioners and organizations to refine the tools as the project advances. A selection of groups we’ve presented to or conducted workshops with recently is listed below.

Open Preservation Foundation Webcast (November 13, 2019)
“Review, Appraisal, and Triage of Mail Project” ([Slides](http://bit.ly/ratomopf2019)) ([OPF link and member recording](https://openpreservation.org/event/review-appraisal-and-triage-of-mail/))

BitCurator User Forum 2019 (October 24-25, 2019)
“NLP and Machine Learning for Digital Curation – Part 2 (Email Analysis)” ([Slides](http://bit.ly/ratombuf2019-part2))

NSDA Digital Preservation 2019 (October 16-17, 2019)
“Tackling Archival Email with Natural Language Processing and Machine Learning” ([Slides](http://bit.ly/ratomdigipres2019))

Learn@DLF 2019 (October 13, 2019)
“NLP and Machine Learning for Born-Digital Materials Part 2 (Collections Containing Email)” ([Slides](https://docs.google.com/presentation/d/1RZM-9egpnSybvlbDqfyRxEH8WvBnF1inS_hNekJCa0g/edit?usp=sharing))

iPRES 2019 (September 16-20, 2019)
“RATOM: Review, Appraisal, and Triage of Mail Project” ([Slides](https://docs.google.com/presentation/d/1i-rU8HiXFxFkX88ahUDgGaI4SOeYXXU-AdFzD0HnBJA/edit?usp=sharing))

Archival Education and Research Institute 2019 (July 8-12, 2019)
“Review, Appraisal, and Triage of Mail Project: Early Development Demos” ([Slides](https://docs.google.com/presentation/d/1CyszWSCoFoxN8ejxZbh7zQctK9j4h0A2NGgSvVIqwTE/edit?usp=sharing))

**ML4ARC Registration is Now Open!** (Originally published April 30, 2019)

Registration for Project RATOM’s User Forum, ML4ARC is now open!

Please visit the [registration page](https://apps.research.unc.edu/events/index.cfm?event=events.eventDetails&event_key=FE7296872F5FC307EB854E8FD11FBB5F6C9D3D6D) to register for the event. Note the registration categories.

For more information about the speakers and the schedule, visit the [event page](https://ratom.web.unc.edu/ml4arc/).

If you have any questions or concerns, contact Anusha Suresh (asuresh@live.unc.edu).

We look forward to seeing you on July 26th!

-RATOM Project Team

**Find us at Best Practices Exchange 2019: New Digital Directions** (Originally published April 11, 2019)

Join team members Cal Lee and Jamie Patrick-Burns in Columbus, Ohio from April 29th to May 1st. They will lead a conference session about RATOM as well as a Birds of a Feather (BOF) Meeting on Machine Learning and Natural Language Processing for Digital Curation.

BOF Meeting Info:

April 30, 2019

4:15-5:00pm

Office 7: Birds of a Feather Group: Machine Learning and Natural Language Processing for Digital Curation. Cal Lee & Jamie Patrick-Burns, facilitators. Room 1B.

Conference Schedule: https://bpexchange.wordpress.com/2019-conference/2019-schedule/

**Save the Date ML4ARC** (Originally published April 11, 2019)

[[/images/posts/ml4arc_announcement4-300x300.png]]

The RATOM Project will host “ml4arc – Machine Learning, Deep Learning, and Natural Language Processing Applications in Archives” July 26, 2019, from 9 a.m.-5 p.m. at Wilson Library, Pleasants Room on the campus of UNC Chapel Hill. The event will focus on applications of machine learning, deep learning, and natural language processing to support use, access, and analysis of digital primary source materials.

The day will include a series of talks by internationally-recognized experts, followed by a set of participant-driven discussions.

For more information and updates on registration [click here](https://ratom.web.unc.edu/ml4arc/)!

**RATOM is alive…** (Originally published January 9, 2019)

More information on this project coming soon!