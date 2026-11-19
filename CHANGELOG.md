# Changelog

## 12.1 — 2026-11-07

- Use Html/Form/Note rather than Para when it is applicable
- Enforces some verification before registering module

## 12.0 — 2026-08-03

- Defer loaded script execution (wait for dmHelper)
- Do not try to talk to server if no internet connection
- Avoid using magic _get(), _set() methods of MetaRecord (2.39+)
- Avoid using magic methods for user preferences and blog settings (2.39+)
- Forgot this one
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible

## 11.0 — 2026-04-29

- Use new MetaRecord::cardinal() method

## 10.6 — 2026-04-09

- DA -&gt; DC

## 10.5 — 2025-12-14

- A11y: add en empty alt attribute to icon image in module title

## 10.4 — 2025-10-25

- Do not look for oldies

## 10.3 — 2025-10-11

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 10.2 — 2025-09-22

- Use backend services rather than static calls

## 10.1 — 2025-09-11

- Review context checking: admin only for all backend

## 10.0 — 2025-09-07

- DC 2.36 compliance
- No need (it's already defined in dmHelper)

## 9.0 — 2025-06-03

- Use dmHelper 5.0+
- Remove unnecessary comments

## 8.1 — 2025-06-03

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 8.0 — 2025-05-04

- Use timestamp Html/Form/Component

## 7.2 — 2025-03-06

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.1 — 2025-02-24

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.0 — 2025-01-09

- 2.33 compliance

## 6.0 — 2024-12-05

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.5.1 — 2024-12-05

- Ensure returned nb by REST method is numeric (int)

## 5.5 — 2024-11-13

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.4 — 2024-09-05

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.3.1 — 2024-06-17

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.3 — 2024-06-17

- Add visual information about statuses (also in link title)

## 5.2 — 2024-01-07

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.1 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- 2.28 compliance

## 4.0 — 2023-08-23

- Dotclear 2.27 compliance, PHP 8.1+

## 3.5 — 2023-07-03

- Add refresh interval setting (still 30 seconds by default)

## 3.4 — 2023-06-30

- Switch to svg icon

## 3.3.1 — 2023-06-27

- Add local static $init variable

## 3.3 — 2023-06-19

- Fix URLs

## 3.2 — 2023-06-19

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 3.1.1 — 2023-05-29

- Fix small/large

## 3.1 — 2023-05-13

- Use My::id() rather than string

## 3.0 — 2023-05-03

- Update fr
- Prepare 2.26
- Minified versions
- New install

## 2.0 — 2022-11-29

- Avoid notice on new installation

## 1.7 — 2022-11-25

- 2.24 compliance

## 1.6 — 2022-08-15

- Update default branch in _define.php for alternative repository
- Add alternative repository

## 1.5 — 2021-08-06

- Dotclear 2.19 compliance

## 1.4.2 — 2020-05-19

- Fix PostgreSQL and SQLite syntax for recents comments

## 1.4.1 — 2020-05-02

- Avoid undefined display

## 1.4 — 2020-04-07

- No more No more inline JS
- Create LICENSE

## 1.3 — 2019-09-19

- Remove hg files
- use typed form fields
- Next Dotclear 2.15+ release will 1.3
- Use let and const rather than var (ES2015/ES6), rewrite promise
- Missing requirement update
- Some arrays missing
- Forgot this one
- short notation for array (array() → [])
- Autres correctifs et améliorations.

## 1.2 — 2018-01-27

- Add symbol for new comments
- Use CSS3 animation rather than JS for background color animation for new comments, next release will be 1.2

## 1.1 — 2017-06-28

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 1.0 — 2016-08-16

- dc 2.8 min, next release will be 1.0
- Tiny adjustment in CSS

## 0.9.1 — 2015-11-07

- Do not ignore own comments and trackbacks

## 0.9 — 2015-11-06

- Add badge display option

## 0.8 — 2015-11-05

- Add auto-refresh option
- Using dcPage::cssLoad, dcPage::jsLoad and dcPage::getPF is a better way to load plugin resources

## 0.7 — 2015-10-16

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 0.6 — 2013-10-04

- new _define.php
- New icon
- No more $GLOBALS at top level, and various
- Cope with dashboard box sizes
- Plural forms
- various (next release will be 0.6)
- 2.6 user pref compliance
- 2.6 admin form compliance, end
- Autres correctifs et améliorations.

## 0.5 — 2012-11-29

- 0.5
- Missing = between for and " in some label tags
- harmonize &lt;label&gt;&lt;/label&gt; in forms
- Add missing files
- Revert to original name and desc in define.php of plugins. Localized versions are not required here.
- Retrocompatibility with 2.4.4 behaviours
- Update for future DC 2.5

## 0.4.1 — 2012-05-03

- Version 0.4.1
- Message complété si nécessaire

## 0.4 — 2012-04-12

- Ajout de l'option de l'âge max des commentaires affichés

## 0.3 — 2012-03-30

- New option : exclude junk comments

## 0.2.1 — 2012-03-28

- Minor change ; use comment_dt instead of comment_upddt

## 0.2 — 2012-03-27

- Adds author, date, time options
- Limit to 30 comments if no nb given
- Version 0.1

## 0.1 — 2012-03-25

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.
