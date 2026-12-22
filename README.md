# Trailhead: Algebra Review for MA 122
Short review lessons for MA 122 at the University of South Carolina. The lessons are in `source/trailhead/`, and the list of chapters is in `source/trailhead.ptx`. They are separate from the original book, *Active Prelude to Calculus*, which is described below and has not been changed.

**Build it on GitHub.** Open the Actions tab, choose "Build Trailhead", and choose "Run workflow". When the run finishes, download `Trailhead-Website` from the bottom of its page.

**Put it on a web server.** Unzip the website into a folder that the server makes public, such as `trailhead`. The pages are plain files and need no database or login. Students need an internet connection, because the math display loads from a public server. The address must begin with `https`.

**Add it to Blackboard Ultra.** In Course Content, choose the plus sign, then Create, then Link, and paste the address. Link to `start-here.html` for the whole site, or to one lesson, such as `factoring.html`.

**License.** CC BY-SA 4.0, the same as the original book.

---

# Active Prelude to Calculus
Repository for the PreTeXt source for Active Prelude to Calculus.

Active Prelude to Calculus is available from https://www.activecalculus.org/apc. 

# quickstart instructions
1. Clone this repository.
1. Install the [PreTeXt-CLI](https://pypi.org/project/pretextbook/)
1. Execute `pretext generate webwork` to prepare the WeBWorK problems. (This
   step needs to be done any time you change a WeBWorK problem.)
1. Then execute `pretext build html`, `pretext view html`, `pretext build pdf`, `pretext
   build latex`. We suggest building the LaTeX and then building the
   PDF manually, as the CLI doesn't cycle through building the PDF
   enough times to get it right yet.
