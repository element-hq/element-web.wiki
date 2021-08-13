We have ~100 new issues every week, we want to have a structure for triage which ensures new issues are labelled correctly and are actively processed. Our secondary, longer term, goal is to reduce the backlog.

## Proposed process
Create the role of issue wrangler. The role will rotate between developers on the team every week. The responsibility of the issue wrangler is to:
* Do initial assessment on incoming issues
* Redirect issues to appropriate sources if needed
* Re-triage based on corporate priorities as indicated by management
* Pick out highest priority issues and work on them for the allocated time every week

## Workflow
Every morning, the issue wrangler:
* Will label new issues with:
  * One T-* label (usually T-enhancement or T-defect)
  * One P-* label 
  * One S-* label for T-defect
  * X-* and A-* labels as needed
* Request more information as needed on new issues
* Update new issue description and titles as needed to be useful
* Review any issues wrangled by community members since their last review
* Review any issues updated with more information
* If priority is questionable post-triage, refer to Engineering Manager
* Move priority defects to the priority bug column on [the web app team project board](https://github.com/vector-im/element-web/projects/11). These are defects labelled with:
  * A11y and S-Critical
  * S‑Critical and P‑High
  * S‑Critical and P‑Medium
  * S‑Major and P‑High
  * Defects with other labels which have been agreed by the team as being high priority

## Prioritisation

Priority was defined as a subjective feel for how important the issue is. Issue priority is in fact made up of a number of criteria such as risk, cost, impact, prevalence and severity. To keep the process simple, we will use prevalence and severity to create a basic risk assessment matrix to use objective criteria to ease primary prioritisation.

|                  | Prevalence (score) |   3  |    2   |  1  |
|------------------|:------------------:|:----:|:------:|:---:|
|**Severity (score)**|                    | High | Medium | Low |
|        **4**       |      Critical      |  12  |    8   |  4  |
|        **3**       |        Major       |   9  |    6   |  3  |
|        **2**       |        Minor       |   6  |    4   |  2  |
|        **1**       |      Tolerable     |   3  |    2   |  1  |

Note that scores correspond to the impact of the label. Combinations with a score of 8-12 will be prioritised for picking up by the team in the first instance because they are the most visible with the severest effect on the users. These defects will be added to the “Priority bugs” column for developers to pick out as needed.

| Labels                                                                 | Equivalent priority | What it means                                                                                                                                                       |
|------------------------------------------------------------------------|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| S‑Critical and P‑High<br>S‑Critical and P‑Medium<br>S‑Major and P‑High<br>A11y and S-Critical | P1                  | These issues should be worked on in this sprint or next sprint. If the backlog of issues is too long, we should reevaluate why the bugs are not caught earlier.     |
| S‑Critical and P‑Low<br>S‑Major and P‑Medium<br>S‑Minor and P‑High     | P2                  | When all the highest priority bugs are done, this is the next set to tackle. Ideally we should be fixing a few issues from this group every week.                   |
| S‑Major and P‑Low<br>S‑Minor and P‑Medium<br>S‑Tolerable and P‑High    | P3                  | These issues are wishful thinking for now. We hope to get to them one day, but they are low priority. There are likely to be some good new contributor issues here. |
| S‑Minor and P‑Low<br>S‑Tolerable and P‑Medium<br>S‑Minor and P‑Low     | P4 and P5           | These issues are unlikely to be actively looked at by the webapp team, but may be picked up by the community.                                                       |