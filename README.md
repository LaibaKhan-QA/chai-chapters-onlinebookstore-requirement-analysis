# Assignment 1: Chai & Chapters Requirement Analysis

Requirement analysis for **Chai & Chapters**, an Urdu and English online bookstore, written as my first QA internship assignment (10Pearls Shine).

**Author:** Laiba Khan, QA Intern

## The project

Chai & Chapters is an online bookstore for readers who like their stories with a cup of tea. It stands out with an Urdu and English catalog, local payments (PKR, Cash on Delivery, JazzCash, Easypaisa), book samples, gift notes and a wishlist.

## The document

The full analysis is the Word file in this repository. Click the file and press **Download** to open it in Word or Google Docs.

| Section | Content |
|---|---|
| Requirement understanding | Business goal, personas, workflows, 11 assumptions and questions |
| Functional requirements | 17 requirements, plus 8 missing ones I identified |
| Non-functional requirements | 9 measurable requirements |
| User stories | 17 stories with priority and story points |
| Acceptance criteria | 21 main Gherkin scenarios |
| Edge cases | Boundary value table and 48 negative and edge-case scenarios |
| Sprint planning | Sprint backlog, product backlog, Definition of Done, risks |
| Traceability matrix | Requirements linked to stories and test scenarios |

## QA approach

I wrote it from a tester's point of view: unclear points are listed with the assumption used, boundary values are tested just below, on and just above each limit, and every requirement is traced to a user story and test scenarios.

```gherkin
Scenario: Search for a book by title
  Given the user is on the bookstore homepage
  When the user searches for "The Alchemist"
  Then search results are displayed
  And the first result is titled "The Alchemist"
```

**Tools and techniques:** Gherkin, requirement analysis, user stories, boundary value analysis, sprint planning.

*Note: numbers such as the 5-copy limit and 30-minute timeout are assumptions listed in section 1.8 of the document.*
