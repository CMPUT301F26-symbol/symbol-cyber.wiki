# Tool Use and Collaboration

**CMPUT 301 — Symbol Cyber | Project Part 2: Preparation**  
**Documentation owner:** Dean Elbery  
**Repository:** [CMPUT301F26-symbol/symbol-cyber](https://github.com/CMPUT301F26-symbol/symbol-cyber)  
**Wiki:** [Symbol Cyber Wiki](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki)

## Overview

Our team uses GitHub to organize, document, and track work for the Symbol Cyber campsite reservation project. The repository and its GitHub Wiki are the submission locations for Part 2. Every team member is responsible for making their own contributions visible through GitHub commits, wiki edits, and assigned issues.

This page explains how we use our tools, where to find each deliverable, and how to verify that our GitHub workflow meets the Part 2 requirements.

## Tools and Their Purposes

| Tool | How we use it | Where to find it |
| --- | --- | --- |
| **GitHub Repository** | Version control and the central location for the project README, `.gitignore`, and project files. | [Repository](https://github.com/CMPUT301F26-symbol/symbol-cyber) |
| **GitHub Issues** | Track each user story separately, including its description, explanation, acceptance criteria, story points, and risk. | [Issues](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues) |
| **GitHub Projects** | Organize issues by status (**To do**, **In progress**, **Done**) and track each member's assigned work. | [Repository Projects](https://github.com/CMPUT301F26-symbol/symbol-cyber/projects) |
| **GitHub Wiki** | Publish the product backlog summary, annotated UI mockups, storyboards, CRC cards, and this Tool Use page. | [Wiki Home](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki) |
| **Git and GitHub commit history** | Provide an attributable history of changes made by each team member. | [Commits](https://github.com/CMPUT301F26-symbol/symbol-cyber/commits/main) |
| **`README.md`** | Explain the project, list deliverables and team members, document collaboration guidelines, and disclose AI-tool assistance. | [Project README](https://github.com/CMPUT301F26-symbol/symbol-cyber/blob/main/README.md) |
| **`.gitignore`** | Prevent generated or local-only files from being committed when added and configured for the project. | Repository root (to be verified/created) |

## Project Deliverables and Navigation

All four Part 2 deliverables should be accessible from the Wiki home page.

| Deliverable | Wiki page | Responsible team members |
| --- | --- | --- |
| **1. Product Backlog** | [Product Backlog](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki/Product-Backlog) | Fahad Khan, Amr Soliman |
| **2. UI Mockups and Storyboards** | [UI Mockups](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki/UI-Mockups) and [Storyboards](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki/Storyboards) | Aalok Mishra, Abhishek Mishra |
| **3. CRC Cards** | [CRC Cards](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki/CRC-Cards) | Noor Alam |
| **4. Tool Use** | **This page** | Dean Elbery |

The backlog, mockups, storyboards, and CRC cards should use the same user story identifiers. The mockups and storyboards must be **embedded as PNG images directly in the Wiki**, rather than submitted only as external design links.

## GitHub Issues and Project Board

Each user story is tracked in its **own GitHub Issue** using its original user story identifier (for example, `US 03.12.01`). Issues should include:

- The original user story description from the project specification.
- An explanation of the story in the team's own words.
- Testable acceptance criteria.
- A story point estimate.
- A risk classification: **low**, **medium**, or **high**.
- A clear marker for stories planned for the **Part 3 halfway checkpoint (November 6, 2026)**.

Every user story issue must appear on the GitHub Project board. Each team member must be assigned **at least one issue** and keep its board status current: **To do**, **In progress**, or **Done**. The Product Backlog Wiki page should summarize each story's identifier, points, risk, and halfway-checkpoint status.

## Individual Contributions and Collaboration

To make work attributable and avoid conflicting changes, our team follows these rules:

1. **Use your own GitHub account.** Each member makes their own commits or wiki edits; do not commit on another member's behalf.
2. **Track ownership visibly.** Assign at least one issue per member and update its status as the work progresses.
3. **Keep the Wiki current.** Document finished work in the appropriate deliverable page, and maintain working navigation links from the Wiki home page.
4. **Avoid rewriting shared history.** Do not rebase or force-push shared branches. Configure Git with `git config pull.rebase false`.
5. **Review cross-deliverable consistency.** Match user story numbers across issues, screens, storyboards, and CRC cards. Check CRC collaborators for consistency.
6. **Record team feedback.** Keep [Project Part 2 Feedback](Project-Part-2-Feedback) separate from [Sprint Planning and Reviews](Sprint-Planning-and-Reviews). Document instructor feedback, unresolved gaps, the person responsible, and a target completion date in the appropriate record.

**Evidence of individual activity:** [Repository commits](https://github.com/CMPUT301F26-symbol/symbol-cyber/commits/main), [contributors](https://github.com/CMPUT301F26-symbol/symbol-cyber/graphs/contributors), issue assignees, Project board statuses, and each Wiki page's **History** view. Wiki edits and repository commits are separate histories; check both.

## README, `.gitignore`, and AI Tool Disclosure

The repository's [main README](https://github.com/CMPUT301F26-symbol/symbol-cyber/blob/main/README.md) provides an overview of the project, links to deliverables, team assignments, contribution guidelines, and AI-tool disclosures.

The README must disclose **which AI tools were used, how they were used, and a rough estimate of the amount of AI assistance**. The team must review and finalize this disclosure before submission. The Wiki does not replace the required README disclosure.

A project-appropriate `.gitignore` should also be maintained in the repository root to exclude local/build/generated files where applicable. Its exact entries depend on the technology and files used by the team.

## Part 2 Verification Checklist

Use this checklist before the **October 20, 2026, 5:00 PM** submission deadline. Unchecked items are **not claims that the requirement has been completed**.

### Repository and Wiki
- [ ] The Wiki home page links to **all four** Part 2 deliverables, including this Tool Use page.
- [ ] The repository README is up to date; its Tool Use link points to the actual Wiki page.
- [ ] The README includes a finalized AI usage disclosure and rough overall estimate.
- [ ] A suitable `.gitignore` exists in the repository root.
- [ ] All final materials are in the team GitHub repository and Wiki.

### Backlog and Project Board
- [ ] There is one GitHub Issue for every user story in the project specification.
- [ ] Each issue includes the required description, explanation, criteria, points, and risk.
- [ ] Each issue appears on the Project board, with a current status.
- [ ] Every team member has at least one assigned issue.
- [ ] Halfway-checkpoint stories are visibly marked, and the Wiki backlog summary is complete.

### Mockups, Storyboards, and CRC Cards
- [ ] Mockups and storyboards are embedded as PNGs in the Wiki; screen-to-story mappings are available.
- [ ] Every storyboard transition arrow includes its triggering action.
- [ ] Main flows for entrant, campsite owner, and administrator are represented.
- [ ] CRC cards cover the important domain classes and use action-based responsibilities.
- [ ] User story references and CRC collaborators are consistent across the deliverables.

### Individual Accountability
- [ ] Each member has their own visible commit(s) or Wiki edit(s).
- [ ] Team members have checked their issue assignments and board statuses.
- [ ] Instructor feedback and final gaps, owners, and target dates are documented.
- [ ] Each member completes their own Canvas peer review by **October 21, 2026, 5:00 PM**.

## Relevant Links

- [GitHub Repository](https://github.com/CMPUT301F26-symbol/symbol-cyber)
- [GitHub Wiki](https://github.com/CMPUT301F26-symbol/symbol-cyber/wiki)
- [GitHub Issues](https://github.com/CMPUT301F26-symbol/symbol-cyber/issues)
- [GitHub Projects](https://github.com/CMPUT301F26-symbol/symbol-cyber/projects)
- [Main README](https://github.com/CMPUT301F26-symbol/symbol-cyber/blob/main/README.md)

---

*Maintained by Dean Elbery as part of the CMPUT 301 Symbol Cyber team documentation. Checklist items should be updated only after they have been verified in GitHub.*