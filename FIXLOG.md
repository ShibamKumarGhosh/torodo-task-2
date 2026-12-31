# Task 2: Bug-Fix Sprint with a Fix Log

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-106 | Fixed | A later CSS rule gave every status badge the green background. | css/style.css: removed background and color from .status-list .badge. | Home page on phone: Running green, Delayed amber, Cancelled red. | https://github.com/ShibamKumarGhosh/torodo-task-2/commit/319af72 |
| WEB-107 | Fixed | A fixed height of 260px with width 100% distorted the photo. | css/style.css: changed the photo height to auto. | Jetties page on phone: the sun is round. | https://github.com/ShibamKumarGhosh/torodo-task-2/commit/539d7a8 |
| WEB-108 | Fixed | The Lohapul section had the id kaithi-ghat, so #lohapul had no target. | jetties.html: changed the section id to lohapul. | Tapped Lohapul in the list: page jumps to the section. | https://github.com/ShibamKumarGhosh/torodo-task-2/commit/6567641 |
| WEB-110 | Fixed | The time format function did not add leading zeros. | js/next-ferry.js: padded hours and minutes to two digits. | Home page: times show two digits, e.g. 05:30. | https://github.com/ShibamKumarGhosh/torodo-task-2/commit/ae2f858 |
| WEB-112 | Fixed | The page title was the placeholder Untitled and there was no description. | fares.html: added a clear title and a meta description. | Fares page: browser tab shows the new title. | https://github.com/ShibamKumarGhosh/torodo-task-2/commit/c111a76 |
