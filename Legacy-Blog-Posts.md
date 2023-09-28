_Note: These posts were originally created at https://ratom.web.unc.edu/. They have been replicated here to ensure ongoing access._

**Latest release: libratom 0.6.0** (June 7, 2022)

We’ve recently released libratom 0.6.0. The major new features in this release include an updated database schema to store per-field email header metadata, and a modification to the ratom CLI to automatically parse out and validate all headers fields individually when run with the “-m” flag. This release also includes an update to ensure compatibility with spaCy 3.3, and various other dependency and security updates. Python 3.10 support (introduced in release 0.5.7) carries over.

**2022 Development Updates** (February 28, 2022)

Following the last stable release (0.5.5) of [libratom](https://pypi.org/project/libratom/0.5.5/) in December 2021, we’ve taken some time over the past two months to gather community feedback regarding features, performance, and use cases. As we refine our feature roadmap, we’ll soon be releasing an interim update that adds support for Python 3.10 and updates the default spaCy used to 3.2. Stay tuned!

**Latest release: libratom 0.5.4** (September 22, 2021)

We’ve recently released libratom 0.5.4, which includes testing to ensure compatibility with spaCy 3.1, along with various dependency updates. With this release, the libratom CI pipeline has now been rebuilt using GitHub Actions. Tested environments include Python 3.7, 3.8, and 3.9.

**Release news and updates through libratom 0.5.2** (May 28, 2021)

If you follow us on Twitter (@RATOM_Project) or GitHub (https://github.com/libratom), you may have seen a couple of months months back that we released libratom 0.5.0. This made spaCy 3.0 the default NLP platform for the tool, providing access to a range of new models for named entity recognition. This release also added official tested support for Python 3.9, and dropped official testing for Python 3.6 (although functionality should remain unaffected).

Recently, we’ve released libratom 0.5.2, a maintenance bump that updates some out-of-date dependencies (including those with security advisories) in the official release.

Our current testing indicates that at this stage the core library and support CLI tools are stable on all supported platforms, though we may explore additions to the schema as additional community requests come in. You can download the latest release on [PyPI](https://pypi.org/project/libratom/) or read detailed instructions on installation and usage on [GitHub](https://github.com/libratom/libratom).

**Registration open for RATOM Webinar: February 2021 Application and Development Updates** (February 10, 2021)

The RATOM Project is hosting a webinar on February 19, 2021 at 11:00am EST. This is a free event focused on recent updates to the RATOM software and its applications for an array of email archiving tasks.

[Click here to register](https://forms.gle/CLKR8B5zkprz2wGQ9)

If you have any questions please feel free to [contact us](mailto:ratom@protonmail.com).