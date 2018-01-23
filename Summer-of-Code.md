# Ideas for Google Summer of Code 2018

These are some of the ideas compiled by the JASP developers. The projects range from testing code to implementing statistical analyses in R. There are primarily 3 languages used in the projects - C++, Javascript and R. Most of the projects require only one of the languages.

Please note that this list does not include all the possible projects; new and interesting ideas are always welcome.

**If you are looking to get started with JASP development**, please go through the development docs mentioned in our github page.

## Tests for core JASP
The main framework of JASP does not have enough unit tests. The JASP-Tests sub-project has a few tests that have not been maintained for a long time. This project involves writing a few tests for some of the core functionality using the [QTestLib framework](https://doc.qt.io/archives/qt-4.8/qtestlib-manual.html) (You are welcome to explore and set up the [googletest](https://github.com/google/googletest) framework)

**Difficulty** - 7/10

**Deliverables** - Due to the limited coding period, we feel that a good starting point would be write the tests for the various importers used in JASP - csv, sav, jasp importers; test for OSF login.

**Necessary knowledge** - good familiarity with C++, familiarity with QT framework and QTestLib framework.

**Potential mentor(s)** - Bruno Boutin, Akash Raj

**Recommendations** - This is a rather large project, so a good proposal would contain the functionality that will be tested - this would involve going through the codebase and identifying some of the major parts to be tested.





