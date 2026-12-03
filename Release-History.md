**1.25.9 2026/12/03**
- Improved the dependency line drawing on the Gantt chart.
- Improved menu appearance on the Gantt chart.

**1.25.7 2026/11/22**
- Improved the performance of the Gantt chart.

**1.25.6 2026/11/20**
- Improved the performance of the Gantt chart.

**1.25.5 2026/08/17**
- Fixed an issue where multiple errors were reported when the power-up was disabled.

**1.25.4 2026/08/17**
- Fixed an issue where the Redmine URL could not be entered with a backslash 'https://'.

**1.25.3 2026/06/28**
- Updated to refine error handling and remove the trailing slash from the Redmine URL in the settings.

**1.25.2 2026/06/19**
- Updated to log the stack trace to CloudWatch.

**1.25.1 2026/06/01**
- Fixed the creation of a new issue failing in the Gantt chart when a proxy connection was used.

**1.25.0 2026/05/31**
- Supported dark mode

**1.24.5 2025/06/26**
- Fixed a minor message typo.

**1.24.4 2025/06/24**
- Updated to load the latest version of react-bootstrap from CDN.
- Updated the error message for network error to guide enabling the "access via proxy" option.

**1.24.3 2025/05/31**
- Updated to log more detailed tags.
  - card-wo-issue
  - proxy

CDN loading errors are also detected.

**1.24.2 2025/05/29**
- Fixed the error that the RedSync section on the card showed nothing, and react-bootstrap could not be found (404) on the CDN. (See [here](https://github.com/pvisionjp/redsync/issues/71))

**1.24.1 2025/05/20**
- Fixed the error that the date and bar views did not scroll synchronously.(See [here](https://github.com/pvisionjp/redsync/issues/70))

**1.24.0 2025/04/23**
- All functions are available for free (no Pro license anymore).
- Changed to log events to CloudWatch for statistical analysis
  - board ID
  - member ID
  - IP address

> [!NOTE]
>Both the board ID and the member ID are Trello's internal IDs and do not include personal information.

**1.23.1 2024/03/16**
- Fixed the error that the sync failed when the timezone had a minus offset.
- Fixed the error that the Cancel of sync operation showed an incorrect message (Unknown Error).

**1.23.0 2023/11/28**
- Removed the limitation on the number of child issues to sync.
- Fixed the problem that the Start Sync button on the Sync with Redmine panel did not respond when it was hit immediately after the panel was displayed.

**1.22.2 2023/10/30**
- Changed icons for better visualization
- Fixed the error message for Sync with Redmine when the user is not the same person who saved the settings.

**1.22.1 2023/10/23**
- Added the link to the Admin help page on the Settings page.

**1.22.0 2023/10/23**

- [Enhancement #61](https://github.com/pvisionjp/redsync/issues/61)

  Supported the Personal Plan, which enables full functions without a fee when the number of board members is one.


**1.21.3 2023/10/13**

- [Defect #60](https://github.com/pvisionjp/redsync/issues/60)
- [Defect #62](https://github.com/pvisionjp/redsync/issues/62)


**1.21.2 2023/09/11**

- [Defect #57](https://github.com/pvisionjp/redsync/issues/57)
- [Defect #58](https://github.com/pvisionjp/redsync/issues/58)
- [Defect #59](https://github.com/pvisionjp/redsync/issues/59)

**1.21.1 2023/09/09**

- [Enhancement #51](https://github.com/pvisionjp/redsync/issues/51)
- [Defect #50](https://github.com/pvisionjp/redsync/issues/50)
- [Defect #52](https://github.com/pvisionjp/redsync/issues/52)
- [Defect #54](https://github.com/pvisionjp/redsync/issues/54)
- [Defect #55](https://github.com/pvisionjp/redsync/issues/55)
- [Defect #56](https://github.com/pvisionjp/redsync/issues/56)

**1.20.0 2023/07/10**

- [Enhancement #48](https://github.com/pvisionjp/redsync/issues/48)

**1.19.0 2023/07/05**

- [Enhancement #45](https://github.com/pvisionjp/redsync/issues/45)
- [Enhancement #47](https://github.com/pvisionjp/redsync/issues/47)

**1.18.1 2023/07/03**
- [Defect #49](https://github.com/pvisionjp/redsync/issues/49)

**1.18.0 2023/06/27**

- Supported: Syncing of issues from subprojects
    - Settings for Sync with Redmine provides three options: 1) Include subprojects, 2) Exclude subprojects, 3) Follow the Redmine settings
    - Gantt chart shows the issues from subprojects under the main project (subprojects are not displayed on the Gantt chart)

**1.17.0 2023/06/15**

- [Enhancement #43](https://github.com/pvisionjp/redsync/issues/43)
- [Enhancement #44](https://github.com/pvisionjp/redsync/issues/44)
- Minor UI refinements (Sync with Redmine)

**1.16.0 2023/06/11**

- [Enhancement #41](https://github.com/pvisionjp/redsync/issues/41)
- Minor UI refinements (Sync with Redmine / Account Link)

**1.15.3 2023/06/09**

- [Defect #42](https://github.com/pvisionjp/redsync/issues/42)

**1.15.2 2023/06/07**

- [Defect #38](https://github.com/pvisionjp/redsync/issues/38)
- [Defect #39](https://github.com/pvisionjp/redsync/issues/39)
- [Defect #40](https://github.com/pvisionjp/redsync/issues/40)
- Enhancement: Reduced the size of pluginData stored in a Card, so that the limitation on the number of links is now eased (around 50).


**1.15.1 2023/06/04**

- [Defect #34](https://github.com/pvisionjp/redsync/issues/34)
- [Defect #35](https://github.com/pvisionjp/redsync/issues/35)
- [Defect #36](https://github.com/pvisionjp/redsync/issues/36)
- [Defect #37](https://github.com/pvisionjp/redsync/issues/37)


**1.15.0 2023/06/02**

- [Defect #32](https://github.com/pvisionjp/redsync/issues/32)
- [Enhancement #33](https://github.com/pvisionjp/redsync/issues/32)

**1.14.2 2023/05/24**

- [Defect #30](https://github.com/pvisionjp/redsync/issues/30)

**1.14.1 2023/05/23**

- [Defect #29](https://github.com/pvisionjp/redsync/issues/29)

**1.14.0 2023/05/20**

- Supported grabbing a node of the issue tree on the Gantt chart
- Display the Gantt menu on the board menu even if a user has not been authorized

**1.13.2 2023/05/08**

- [Defect #23](https://github.com/pvisionjp/redsync/issues/23)
- [Defect #25](https://github.com/pvisionjp/redsync/issues/25)
- [Defect #26](https://github.com/pvisionjp/redsync/issues/26)
- [Defect #27](https://github.com/pvisionjp/redsync/issues/27)
- [Defect #28](https://github.com/pvisionjp/redsync/issues/28)

**1.13.1 2023/02/14**

- [Defect #18](https://github.com/pvisionjp/redsync/issues/18)
  - Time report menu displayed in Japanese with en-us locale
- [Defect #19](https://github.com/pvisionjp/redsync/issues/19)
  - Redmine data section title displayed in Japanese with en-us locale
- [Defect #20](https://github.com/pvisionjp/redsync/issues/20)
  - Title of settings window displayed in Japanese with en-us locale
- [Defect #21](https://github.com/pvisionjp/redsync/issues/21)
  - List menu for sorting by priority displayed in Japanese with en-us locale

**1.13.0 2023/02/13**

- Supported the Gantt editing function

**1.12.3 2023/02/08**

- [Defect #17](https://github.com/pvisionjp/redsync/issues/17)
  - Gantt: Children of closed issues are not displayed

**1.12.2 2023/02/08**

- [Defect #16](https://github.com/pvisionjp/redsync/issues/16)
  - Gantt: When the exclude the closed issues is unmarked, the bar chart is incorrectly displayed

- [Defect #15](https://github.com/pvisionjp/redsync/issues/15)
  - Gantt: Setting to include the closed issue not saved

- [Defect #14](https://github.com/pvisionjp/redsync/issues/14)
  - Gantt: When creating a new dependency, the initial delay is shorter by one day than the gap between two issues

**1.12.1 2023/01/10**

- [Defect #12](https://github.com/pvisionjp/redsync/issues/12)
  - Incorrect relations are displayed in the popup for a bar chart
- [Defect #13](https://github.com/pvisionjp/redsync/issues/13)
  - Delay of relation can be set to minus

**1.12.0 2023/01/08**

- Added the project bar on the Gantt chart

**1.11.0 2022/11/22**

- Improved the Gantt chart presentation (additional grid lines for dates)

**1.10.1 2022/11/11**

- Added more security protection (rebuild only)

**1.10.0 2022/11/10**

- Supported labels on Gantt bars

**1.9.2 2022/11/08**

- [Defect #11](https://github.com/pvisionjp/redsync/issues/11)
  - Popover not displayed on Gantt bars

**1.9.1 2022/11/07**

- [Defect #10](https://github.com/pvisionjp/redsync/issues/10)
  - Wrong Presentation of the Gantt Chart

**1.9.0 2022/11/07**

- [Defect #9](https://github.com/pvisionjp/redsync/issues/9)
  - Board menu for Gantt is not displayed for a user other than the Admin user
- [Defect #8](https://github.com/pvisionjp/redsync/issues/8)
  - Board menus are displayed in the browser's locale

**1.8.0 2022/11/03**

- Supported Gantt chart display
- [Defect #7](https://github.com/pvisionjp/redsync/issues/7)
  - Unable to Sync CustomFields from Trello to Redmine

**1.7.0 2022/09/26**

- Added links in the Settings to the user guide
- Added a Spinner to the Settings for initial loading ...

**1.6.0 2022/09/19**

- Supported including Issue ID in the Card's title.

**1.5.0 2022/09/17**

- Supported RedSync Proxy

**1.4.0 2022/09/10**

- Supported the time reporting from a card

- [Defect #4](https://github.com/pvisionjp/redsync/issues/4)
  - Disabled the custom fields for objects other than issues

- [Defect #5](https://github.com/pvisionjp/redsync/issues/5)
  - Updated the user guide to ask users not to select custom fields that are not assigned to the current project

- [Defect #6](https://github.com/pvisionjp/redsync/issues/6)
  - Sync custom field from Redmine to Trell, even when JSONPis  enabled

**1.3.1 2022/08/18**

- [Defect #3](https://github.com/pvisionjp/redsync/issues/3)
  - Archive the card for the deleted Issue or move it to the list for archive

**1.3.0 2022/08/13**

Supported the List sorting by Issue's priority

- [User Guide (En)](https://pvision.jp/apps/2022/03/17/redsync-power-up/#user-guide-en-sort-list)
- [User Guide (Ja)](https://pvision.jp/apps/2022/03/24/redsync-power-up-jp/#user-guide-ja-sort-list-by-priority)

**1.2.2 2022/08/11**

- Improved the performance of the Custom Field syncing

**1.2.1 2022/08/08**

- [Defect #2](https://github.com/pvisionjp/redsync/issues/2#issue-1331020491)
  - Disable the Custom Fields Syncing from Trello to Redmine in the Advanced Settings screen when JsonP enabled

**1.2.0 2022/08/07**

- Supported access to Redmine without CORS
  - Use JSONP API
  - Only Redmine to Trello syncing

**1.1.0 2022/08/03**

- Supported the synchronization of the custom fields

**1.0.0 2022/05/26**

- Released the first version
