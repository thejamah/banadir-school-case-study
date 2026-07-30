# Banadir Language School

An online language school teaching English and IELTS to students across three language communities, live and fully remote.

**Live: [banadirschool.com](https://banadirschool.com)**

Built and delivered by [TheJamah](https://thejamah.com).

---

## The brief

A school with no website, no enrolment system and no way to place a new student at the right level. Students arrive speaking English, Arabic or Somali, from different countries and time zones. The owner runs the school, not a helpdesk, so anything built had to keep working without him supervising it.

## What we built

A 17-page site with the whole admissions path wired end to end.

**A placement test that grades itself.** A free CEFR test a prospective student takes before they enrol, mapping them from A1 to C1. It scores automatically and returns the result by email. No account, no card, no staff time. That single piece removes the manual assessment call that would otherwise sit in front of every enquiry.

**Enrolment that arrives as a record, not an email.** Applications land as structured entries the school can actually work from, in the school's own accounts rather than ours.

**A signed-document pipeline.** Consent and enrolment forms are downloaded, signed, and uploaded back, and the signed copy lands in the school's own Google Drive. The school owns the paperwork trail, which for a school teaching minors is not a nice-to-have.

**Trilingual by design.** English, Arabic and Somali present on the same page without three separate sites to maintain.

## Stack

| | |
|---|---|
| Site | Static build, 17 pages, prerendered per page for search |
| Hosting | Cloudflare Workers |
| Learning platform | Moodle, with the placement test as a self-marking quiz |
| Documents | Google Drive, in the school's own account |
| Classroom | Google Meet, configured so students with no account can still join |

## Screenshots

![Homepage and the free placement test](screenshots/01-hero-placement-test.jpg)

![Programme structure, four tracks on one CEFR ladder](screenshots/02-programmes.jpg)

## Outcome

Live on the school's own domain. A prospective student can find the school, test their own level, read the syllabus and apply without anyone answering a message. The school owns the domain, the hosting, the learning platform and every document the system produces.

## A note on the source

The source repository is private. The site connects to the school's own accounts and handles applicant and student records, so the code stays closed. Screenshots are from the live public site.

---

Want something similar? [thejamah.com](https://thejamah.com)
