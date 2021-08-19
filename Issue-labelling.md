You can find the full list of project labels [here](https://github.com/vector-im/element-web/labels).

We strive to completely cover all applicable issues with these core labels:

1. __Type__ — Every issue is assigned a type:
   * __[T-Defect](https://github.com/vector-im/element-web/labels/T-Defect):__
     Bugs, crashes, hangs, vulnerabilities, or other reported problems
   * __[T-Enhancement](https://github.com/vector-im/element-web/labels/T-Enhancement):__
     New features, changes in functionality, performance boosts, user-facing
     improvements
   * __[T-Task](https://github.com/vector-im/element-web/labels/T-Task):__
     Refactoring, enabling or disabling functionality, other engineering tasks
   * __[T-Other](https://github.com/vector-im/element-web/labels/T-Other):__
     Questions, user support, anything else

2. __Severity__ — Only issues labelled `T-Defect` are also assigned a severity:
   * __[S-Critical](https://github.com/vector-im/element-web/labels/S-Critical):__
     Prevents work, causes data loss and/or has no workaround
   * __[S-Major](https://github.com/vector-im/element-web/labels/S-Major):__
     Severely degrades major functionality or product features, with no satisfactory
     workaround
   * __[S-Minor](https://github.com/vector-im/element-web/labels/S-Minor):__
     Impairs non-critical functionality or suitable workarounds exist
   * __[S-Tolerable](https://github.com/vector-im/element-web/labels/S-Tolerable):__
     Low/no impact on users

3. __Occurrence__ — All issues labelled `T-Defect` are also assigned a prevalence:
   * __[O-Frequent](https://github.com/vector-im/element-web/labels/O-Frequent):__ Affects or can be seen by most users regularly or impacts most users' first experience (e.g. registration) 
   * __[O-Intermediate](https://github.com/vector-im/element-web/labels/O-Intermediate):__ Affects or can be seen by some users regularly or most users rarely
   * __[O-Low](https://github.com/vector-im/element-web/labels/O-Low):__ Most users are unlikely to come across this or unexpected workflow
 
   This label may also be used for other types of issues.

4. __Area__ — Most issues are assigned one or several "areas" using one of the
   many `A-` prefixed labels, e.g. `A-Composer` or `A-Spaces`. Each area label
   maps to a group of features or portion of the UI surface in the app.

### Other common labels

We have a handful of other labels which are added on an as-needed basis, and not expected to be exhaustive:

* __Exceptions__ — Special flags for issues and pull requests:
  * __[X-Needs-Info](https://github.com/vector-im/element-web/labels/X-Needs-Info):__
    This issue is blocked pending further information from the reporter
  * __[X-Regression](https://github.com/vector-im/element-web/labels/X-Regression):__
    Denotes things breaking which previously worked
  * __[X-Release-Blocker](https://github.com/vector-im/element-web/labels/X-Release-Blocker):__
    Issues which must be resolved before making a release

* __[Easy](https://github.com/vector-im/element-web/labels/Easy)__ / __[Help
  Wanted](https://github.com/vector-im/element-web/labels/Help%20Wanted)__ —
  Well-defined issues which are suitable for folks new to the codebase

* __[A11y](https://github.com/vector-im/element-web/labels/A11y)__ /
  __[Meta](https://github.com/vector-im/element-web/labels/Meta)__ /
  __[I18n](https://github.com/vector-im/element-web/labels/I18n)__ /
  __[Privacy](https://github.com/vector-im/element-web/labels/Privacy)__ /
  __[Security](https://github.com/vector-im/element-web/labels/Security)__ —
  Issues which fall under these conceptual themes (which apply to many software
  projects and are not specific to Element)

* __[Sponsored](https://github.com/vector-im/element-web/labels/Sponsored)__ —
  Used internally by Element to denote issues with external funding

### Ad hoc labels (`Z-`)

We have reserved the `Z-` prefix for ad hoc labels. Please use `#ededed` colour new `Z-\ labels.

Any member of the core team is welcome to create labels beginning with `Z-` for
any purpose, such as tracking personal areas of interest or providing a common
way to label cross-repo initiatives. The prefix avoids interference with the
project's main labels.