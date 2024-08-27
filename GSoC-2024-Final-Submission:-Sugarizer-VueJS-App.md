# GSoC 2024 Final Report: Sugarizer VueJS App

[![Gsoc](https://raw.githubusercontent.com/UtkarshSiddhpura/Google-Summer-of-Code/main/gsoc.png)](https://summerofcode.withgoogle.com/)
[![Sugarlabs](https://raw.githubusercontent.com/UtkarshSiddhpura/Google-Summer-of-Code/main/sugarlabs.png)](https://www.sugarlabs.org/)

_Name - Utkarsh Siddhpura_

_Email - utkarshsiddhpura09876@gmail.com_

_GitHub username - [UtkarshSiddhpura](https://github.com/UtkarshSiddhpura/)_

_Mentor - [ Lionel Laské ](https://github.com/llaske)_

## Introduction

During the Google Summer of Code (GSoC) 2024, I focused on completing the full migration of the Sugarizer app from EnyoJS to the Vue.js framework. The tasks included implementing the remaining screens that were yet to be migrated, and creating a comprehensive tutorial for it, porting and testing on desktop and Android. The successful migration will elevate Sugarizer to version 2.

## Neighborhood View

### Features Implemented

- **Vue.js Migration:** Migrated the entire Neighborhood View from EnyoJS to Vue.js. Shows users and the shared activities between users.
- **UI/UX Enhancements:**: Added Micro animations

### Pull Requests 🛠️

- [Neighborhood view & UI Enhancements #1635](https://github.com/llaske/sugarizer/pull/1635)

![Neighborhood view](https://github.com/UtkarshSiddhpura/Google-Summer-of-Code/blob/main/neighborhoodv2.gif?raw=true)

## Journal View

### Features Implemented

- **Vue.js Migration:** Migrated the Journal View from EnyoJS to Vue.js. Show Journal and Assignment Entries.
- **Journal Management:** Implemented searching, sorting, filtering, selection, and toggling favorites for journal entries.
- **Switch Between journal types Local, Remote and Shared Journal**
- **File Upload/Export:** Support for uploading files and exporting journal entries and document entries.
- **Responsiveness**

### Pull Requests 🛠️

- [Journal view #1648](https://github.com/llaske/sugarizer/pull/1648)

![Journal view](https://github.com/UtkarshSiddhpura/Google-Summer-of-Code/blob/main/journalv2.gif?raw=true)

- Sync and Switch Journal Types feature
![journal types](https://github.com/UtkarshSiddhpura/Google-Summer-of-Code/blob/main/journalTypesv2.gif?raw=true)

## Cross-Platform Compatibility

### Features Implemented

**Platform-Specific Modules** Create modules for web, mobile, and desktop to handle platform-specific functionalities.

![Sugarizer Web/app](https://github.com/UtkarshSiddhpura/Google-Summer-of-Code/blob/main/desktopv2.gif?raw=true)

### Pull Requests 🛠️

- [Fix homescreen icons #1636](https://github.com/llaske/sugarizer/pull/1636)
- [Optimize coloring of homescreen icons #1628](https://github.com/llaske/sugarizer/pull/1628)
- [Use i18next-vue in sandbox app #1637](https://github.com/llaske/sugarizer/pull/1637)

## Additional Features and Bug Fixes

### Features Implemented

- **Bug Fixes:** Resolved critical and non-critical bugs, enhancing platform stability.
- **Code Refactoring:** Improved code readability and maintainability through refactoring.
- **Prompt Component:** Added a prompt to warn users about display issues when logging off.

### Pull Requests 🛠️

- [Fix previous button not working on the select server login screen #1647](https://github.com/llaske/sugarizer/pull/1647)
- [Fix selectbox tests #1645](https://github.com/llaske/sugarizer/pull/1645)
- [Icon component bugs #1644](https://github.com/llaske/sugarizer/pull/1644)
- [Fix i18next not exporting language #1641](https://github.com/llaske/sugarizer/pull/1641)
- [Fix password text not localized #1640](https://github.com/llaske/sugarizer/pull/1640)
- [Optimize show popup method #1633](https://github.com/llaske/sugarizer/pull/1633)
- [Loading animation while getting response from server #1632](https://github.com/llaske/sugarizer/pull/1632)
- [Add Prompt component to show Display warning on logging off #1627](https://github.com/llaske/sugarizer/pull/1627)
- [Update and audit dependencies for Node v18 and above compatibility #1626](https://github.com/llaske/sugarizer/pull/1626)
- [Add reinit feature in Sugarizer v2 #1651](https://github.com/llaske/sugarizer/pull/1651)

## Challenges Faced During Project

1. **Performance Optimization:** Balancing performance across devices with varying resources was a challenge. Implemented lazy loading and optimized functions to minimize unnecessary processing.

2. **Cross-Platform Consistency:** Ensuring consistent behavior across different platforms required testing and adjustments. Cross-device testing.

3. **Legacy Code Refactoring:** Refactoring older code while preserving existing functionality posed significant challenges. carried out incremental refactoring with testing at each stage.

## Acknowledgments 🙏

Huge shoutout to the incredible SugarLabs community and Sugarizer project! Massive thanks 🙌 to my mentor, Lionel Laské 🌟, for being a guiding light. Grateful to Google Summer of Code (GSoC) 🎓 for providing this incredible opportunity. Excited to keep contributing and learning 🚀.
