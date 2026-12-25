# Mola Mola Diving Center – Manual Testing Project

### Project Overview

This repository documents the manual QA testing performed on **Mola Mola Diving Center**, a diving and snorkeling website offering trips, courses, packages and activities in Muscat, Oman.

The project focused on evaluating the website's core functionality and user experience through structured test case design, manual execution, and bug reporting.

**Project Details**

| Information | Details |
|---|---|
| Website | [Mola Mola Diving Center](https://molamoladivingcenter.com/) |
| Developed By | [Deviora Studio](https://deviorastudio.com/) |
| Tested By | Ali Mohamed Abdelsalam |
| Testing Type | Manual Testing |
| Date | October 2026 |

---

## 1. Testing Scope

The testing process covered the main website modules and user interactions to validate their functionality against expected behavior.

| Testing Area | Coverage |
|---|---|
| Navigation | Internal links, page navigation, and redirects |
| Trips & Courses | Information accuracy, content visibility, and linked pages |
| Booking | Booking fields, selection, and pricing summary |
| Forms & Validation | Input handling and field validation |
| Packages | Package details and booking navigation |
| Contact | Contact information and map destinations |
| UI & Responsive Design | Layout, gallery, and content presentation |

---

## 2. Test Execution Summary

A total of **166 manual test cases** were documented and executed. Twelve bugs were found in the first run. After they were fixed, the failed test cases were checked again.

| Metric | First Run | After Retest |
|---|---:|---:|
| Total Test Cases | 166 | 166 |
| Executed | 166 | 166 |
| Passed | 154 | **166** |
| Failed | 12 | **0** |
| Not Executed | 0 | 0 |
| Execution Rate | 100% | 100% |
| Pass Rate | 92.77% | **100%** |
| Fail Rate | 7.23% | **0%** |

*In the retest, only the 12 failed test cases were checked again; the other 154 test cases keep their first-run result.*

**Overall Result:** The first run found 12 bugs (154 of 166 passed). The bugs were fixed and confirmed, so **all 166 test cases now pass, giving a 100% pass rate**.

---

## 3. Bug Reporting & Key Findings

The testing process recorded **12 failed test cases**, documented separately in the Bug Report.

| Bug ID | Area | Reported Finding | Status |
|---|---|---|---|
| BUG_001 | Home – Trip Cards | Linked trip pages had content hidden behind images | ✅ Fixed |
| BUG_002 | Home – Trip Type Cards | Linked trip type pages had content issues | ✅ Fixed |
| BUG_003 | Footer – Contact | The map address opened a different place, not the diving center | ✅ Fixed |
| BUG_004 | Booking Form | The People field accepted 0, negative, decimal and letter values | ✅ Fixed |
| BUG_005 | Booking Form | The People field accepted more than 20 people with no message | ✅ Fixed |
| BUG_006 | Private Trip Pricing | The total stayed at 350 whatever the number of people | ✅ Fixed |
| BUG_007 | Contact Us Page | The map address opened a different place, not the diving center | ✅ Fixed |
| BUG_008 | Courses Page | Booking a package opened the booking page without the chosen package | ✅ Fixed |
| BUG_009 | Courses – Keep Exploring | Linked trip pages had content issues | ✅ Fixed |
| BUG_010 | Packages Page | Booking a plan opened the booking page without the chosen plan | ✅ Fixed |
| BUG_011 | Dive Tips Page | The page returned "404 Not Found" | ✅ Fixed |
| BUG_012 | Gallery – Keep Exploring | Linked trip pages had hidden or missing content | ✅ Fixed |

---

## 4. Retesting

After the development team fixed the 12 bugs, each failed test case was checked again on the website to confirm the fix. The results are in the Retest folder and the summary is in the Retest Report (PDF). Screenshots were not captured during this project, so the repository has no screenshot folders.

| Bug ID | Test Case | First Run | After Fix |
|---|---|---|---|
| BUG_001 | TC_021 | Fail | Pass |
| BUG_002 | TC_023 | Fail | Pass |
| BUG_003 | TC_037 | Fail | Pass |
| BUG_004 | TC_051 | Fail | Pass |
| BUG_005 | TC_052 | Fail | Pass |
| BUG_006 | TC_054 | Fail | Pass |
| BUG_007 | TC_079 | Fail | Pass |
| BUG_008 | TC_102 | Fail | Pass |
| BUG_009 | TC_103 | Fail | Pass |
| BUG_010 | TC_105 | Fail | Pass |
| BUG_011 | TC_108 | Fail | Pass |
| BUG_012 | TC_133 | Fail | Pass |

**Retest Result:** All 12 bugs are fixed, with no open bugs.

---

## 5. Project Deliverables

The repository contains the following testing documents:

| Folder | Document | Description |
|---|---|---|
| Test-Cases | Test Cases (Excel) | Documented test scenarios, expected results, and first-run execution status |
| Bug-Reports | Bug Report (Excel) | Reported failures, reproduction details, and testing observations |
| Final-Report | Final QA Report (PDF) | Project overview, testing metrics, key findings, and final conclusion |
| Retest | Retest Test Cases (Excel) | Test cases after the reported bugs were fixed and checked again |
| Retest-Report | Retest Report (PDF) | Retest summary: the fixed bugs, first run vs retest results, and the 100% final pass rate |

These documents provide a complete record of the manual testing activities performed during the project.

---

## 6. Testing Techniques & Tools

**Testing Techniques**
- Functional Testing
- UI & Responsive Testing
- Input Validation Testing
- Positive & Negative Testing
- Test Case Design & Execution
- Bug Reporting
- Retesting

**Tools Used**
- Microsoft Excel – Test case management and bug documentation
- PDF – Final testing report and retest report

---

## 7. Conclusion

Manual testing was completed with **166 executed test cases** and a **100% execution rate**.

The first run found **12 bugs** in content visibility, contact map addresses, booking validation, private trip pricing, package selection and the Dive Tips page (92.77% pass rate). The bugs were reported, **fixed by the development team, and confirmed by checking each failed case again**. The final result is **no open bugs and a 100% pass rate**. All findings and results are documented in the attached testing deliverables.

---

### Tested By

**Ali Mohamed Abdelsalam**

Junior Software Tester | CS & AI Student – Capital University (formerly Helwan University)

[LinkedIn](https://www.linkedin.com/in/ali-mohamed-abdelsalam/) | [GitHub](https://github.com/Ali-Mohamed-Abdelsalam)

*October 2026*
