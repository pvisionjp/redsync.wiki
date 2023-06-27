**1.18.0 2023/06/27**

- Supported: Syncing of issues from subprojects
    - Settings for Sync with Redmine provides three options, 1) Include subprojects, 2) Exclude subprojects, 3) Follow the Redmine settings
    - Gantt chart shows the issues from subprojects under the main project (subprojects are not displayed on the Gantt chart)

**1.17.0 2023/06/15**

- Supported: [Enhancement #43](https://github.com/pvisionjp/redsync/issues/43)
- Supported: [Enhancement #44](https://github.com/pvisionjp/redsync/issues/44)
- Minor UI refinements (Sync with Redmine)

**1.16.0 2023/06/11**

- Supported: [Enhancement #41](https://github.com/pvisionjp/redsync/issues/41)
- Minor UI refinements (Sync with Redmine / Account Link)

**1.15.3 2023/06/09**

- Fixed: [Defect #42](https://github.com/pvisionjp/redsync/issues/42)

**1.15.2 2023/06/07**

- Fixed: [Defect #38](https://github.com/pvisionjp/redsync/issues/38)
- Fixed: [Defect #39](https://github.com/pvisionjp/redsync/issues/39)
- Fixed: [Defect #40](https://github.com/pvisionjp/redsync/issues/40)
- Enhancement: Reduced the size of pluginData stored in a Card, so that the limitation on the number of links is now eased (around 50).


**1.15.1 2023/06/04**

- Fixed: [Defect #34](https://github.com/pvisionjp/redsync/issues/34)
- Fixed: [Defect #35](https://github.com/pvisionjp/redsync/issues/35)
- Fixed: [Defect #36](https://github.com/pvisionjp/redsync/issues/36)
- Fixed: [Defect #37](https://github.com/pvisionjp/redsync/issues/37)


**1.15.0 2023/06/02**

- Fixed: [Defect #32](https://github.com/pvisionjp/redsync/issues/32)
- Supported: [Enhancement #33](https://github.com/pvisionjp/redsync/issues/32)

**1.14.2 2023/05/24**

- Fixed: [Defect #30](https://github.com/pvisionjp/redsync/issues/30)

**1.14.1 2023/05/23**

- Fixed: [Defect #29](https://github.com/pvisionjp/redsync/issues/29)

**1.14.0 2023/05/20**

- Supported grabbing a node of the issue tree on the Gantt chart
- Display the Gantt menu on the board menu even if a user has not been authorized

**1.13.2 2023/05/08**

- Fixed: [Defect #23](https://github.com/pvisionjp/redsync/issues/23)
- Fixed: [Defect #25](https://github.com/pvisionjp/redsync/issues/25)
- Fixed: [Defect #26](https://github.com/pvisionjp/redsync/issues/26)
- Fixed: [Defect #27](https://github.com/pvisionjp/redsync/issues/27)
- Fixed: [Defect #28](https://github.com/pvisionjp/redsync/issues/28)

**1.13.1 2023/02/14**

- Fixed: [Defect #18](https://github.com/pvisionjp/redsync/issues/18)
  - Time report menu displayed in Japanese with en-us locale
- Fixed: [Defect #19](https://github.com/pvisionjp/redsync/issues/19)
  - Redmine data section title displayed in Japanese with en-us locale
- Fixed: [Defect #20](https://github.com/pvisionjp/redsync/issues/20)
  - Title of settings window displayed Japanese with en-us locale
- Fixed: [Defect #21](https://github.com/pvisionjp/redsync/issues/21)
  - List menu for sorting by priority displayed in Japanese with en-us locale

**1.13.0 2023/02/13**

- Supported the Gantt editing function

**1.12.3 2023/02/08**

- Fixed: [Defect #17](https://github.com/pvisionjp/redsync/issues/17)
  - Gantt: Children of closed issue not displayed

**1.12.2 2023/02/08**

- Fixed [Defect #16](https://github.com/pvisionjp/redsync/issues/16)
  - Gantt: When the exclude the closed issues is unmarked, the bar chart incorrectly displayed

- Fixed [Defect #15](https://github.com/pvisionjp/redsync/issues/15)
  - Gantt: Setting to include the closed issue not saved

- Fixed [Defect #14](https://github.com/pvisionjp/redsync/issues/14)
  - Gantt: When creating a new dependency, the initial delay is shorter by one day than the gap between two issues

**1.12.1 2023/01/10**

- Fixed [Defect #12](https://github.com/pvisionjp/redsync/issues/12)
  - Incorrect relations displayed in the popup for a bar chart
- Fixed [Defect #13](https://github.com/pvisionjp/redsync/issues/13)
  - Delay of relation can be set to minus

**1.12.0 2023/01/08**

- Added the project bar on the Gantt chart

**1.11.0 2022/11/22**

- Improved the Gantt chart presentation (additional grid lines for dates)

**1.10.1 2022/11/11**

- Added more security protection (re-build only)

**1.10.0 2022/11/10**

- Supported labels on Gantt bars

**1.9.2 2022/11/08**

- Fixed [Defect #11](https://github.com/pvisionjp/redsync/issues/11)
  - Popover not displayed on Gantt bars

**1.9.1 2022/11/07**

- Fixed [Defect #10](https://github.com/pvisionjp/redsync/issues/10)
  - Wrong Presentation of the Gantt Chart

**1.9.0 2022/11/07**

- Fixed [Defect #9](https://github.com/pvisionjp/redsync/issues/9)
  - Board menu for Gantt is not displayed for the user other than the Admin user
- Fixed [Defect #8](https://github.com/pvisionjp/redsync/issues/8)
  - Board menus displayed in the browser's locale

**1.8.0 2022/11/03**

- Supported Gantt chart display
- Fixed [Defect #7](https://github.com/pvisionjp/redsync/issues/7)
  - Unable Sync CustomFields from Trello to Redmine

**1.7.0 2022/09/26**

- Added links in the Settings to the user guide
- Added a Spinner to the Settings for initial loading ...

**1.6.0 2022/09/19**

- Supported including Issue ID to Card's title.

**1.5.0 2022/09/17**

- Supported RedSync Proxy

**1.4.0 2022/09/10**

- Supported the time reporting from a card

- Fixed [Defect #4](https://github.com/pvisionjp/redsync/issues/4)
  - Disabled the custom fields for objects other than issues

- Fixed [Defect #5](https://github.com/pvisionjp/redsync/issues/5)
  - Updated the user guide to asking users not to select custom fields that are not assigned to the current project

- Fixed [Defect #6](https://github.com/pvisionjp/redsync/issues/6)
  - Sync custom field from Redmine to Trell even when JSONP enabled

**1.3.1 2022/08/18**

- Fixed [Defect #3](https://github.com/pvisionjp/redsync/issues/3)
  - Archive the card for the deleted Issue or move it to the list for archive

**1.3.0 2022/08/13**

Supported the List sorting by Issue's priority

- [User Guide (En)](https://pvision.jp/apps/2022/03/17/redsync-power-up/#user-guide-en-sort-list)
- [User Guide (Ja)](https://pvision.jp/apps/2022/03/24/redsync-power-up-jp/#user-guide-ja-sort-list-by-priority)

**1.2.2 2022/08/11**

- Improved the performance of the Custom Field syncing

**1.2.1 2022/08/08**

- Fixed [Defect #2](https://github.com/pvisionjp/redsync/issues/2#issue-1331020491)
  - Disable the Custom Fields Syncing from Trello to Redmine in the Advanced Setting screen when JsonP enabled

**1.2.0 2022/08/07**

- Supported access to Redmine without CORS
  - Use JsonP API
  - Only Redmine to Trello syncing

**1.1.0 2022/08/03**

- Supported the synchronization of the custom fields

**1.0.0 2022/05/26**

- Released the first version
