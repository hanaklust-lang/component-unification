# Unifying the username filter across a betting community

Business & UX analysis case study · Hana Klust · Analyst with UX/UI overlap

> [!TIP]
> **Disclaimer:** My own work, described from memory. Diagrams are simplified reconstructions; names and system details are illustrative. No original screens, files or user data are included.

> [!IMPORTANT]
> **A request for a "small visual fix" turned out to be a structural problem.** Through analysis I showed that one filter was really two components with different rules, data sources and privacy needs. I defined the requirements and delivered **2 reusable components that replaced inconsistent filters in 9 places** of the product.

**Keywords:** Business analysis · Requirements engineering · Stakeholder management · User stories & acceptance criteria · UML (use case, activity, sequence) · As-is / to-be analysis · Data & system analysis · Privacy by design · Usability testing · Design systems · Storybook · Agile delivery

---

## Summary (STAR)

| | |
| --- | --- |
| **Situation** | A sports betting platform with a username filter in 9 places of its community. Each place behaved differently, and users got confused. |
| **Task** | The product owner asked me to "unify the filter" – expected to be a quick, cosmetic change. As the sole analyst and designer, I owned it from discovery to developer handover. |
| **Action** | Audited all 9 placements, interviewed the product owner of each section, analysed data sources with developers, and validated the hypothesis with ~10 users. Defined 9 business rules, 5 user stories with acceptance criteria and 3 UML models, then specified 2 components in the design system. |
| **Result** | 9 inconsistent filters → 2 reusable components, shipped across the whole community and reused in other sections without new design work. One consistent behaviour for users, privacy protected for logged-out visitors. |

### Impact at a glance

| 9 → 2 | ~10 |
| :---: | :---: |
| placements unified into 2 components | users in a validation test, added to a running study at no extra cost |

**Expected benefits (estimated, not measured):** faster delivery of new filters thanks to reuse, fewer behaviour-related bugs and support questions, lower maintenance cost of one shared component instead of many variants.

**Contents:** [1. Problem](#1-the-problem-and-the-key-insight) · [2. Approach](#2-how-i-analysed-it) · [3. Solution](#3-the-solution) · [4. Outcome](#4-outcome) · [5. Lessons](#5-lessons-learned) · [Appendix: requirements and UML](#appendix-detailed-artefacts)

---

## 1. The problem and the key insight

Bettors use the username filter to find other bettors and follow their tickets, analyses and ideas. It appeared in 9 places: Ticket feed, Analyses, Blogs, Ideas, the Forum, the bettor search in Settings, the tipping competitions and the survivor game.

The brief: *"Unify the filter – it looks and behaves slightly differently in each section."*

On paper, this was a one-man-day task. Spoiler: it wasn't. "Make it look the same" turned into an audit of nine placements, a conversation with every section owner and two brand-new components.

> [!NOTE]
> **Key insight:** the differences were functional, not visual. Some sections needed to filter content by several bettors, others needed to find one specific bettor. One component could not serve both without confusing users.

## 2. How I analysed it

| Step | What I did | What it showed |
| --- | --- | --- |
| **As-is audit** | Documented every placement on mobile and web: states, limits, history, autocomplete, errors, copy | Two different jobs hidden behind one look |
| **Stakeholder analysis** | Interviewed the product owner of each section | The ticket feed needed several bettors at once; the competitions only one |
| **Data and system analysis** | Worked with developers on data sources and constraints | Data source depends on the placement; search history is stored centrally in the user profile |
| **Privacy review** | Compared logged-in and logged-out access | Logged-out visitors must not be able to discover or track other users |
| **User validation** | Added a scenario to a running usability test, ~10 users | Users expected one consistent behaviour and failed when it differed |

**Why it mattered:** the test confirmed the hypothesis at no extra cost and turned a cosmetic task into a justified structural change.

## 3. The solution

Two components with clear rules for when to use each, validated by the developers and every product owner before development.

| | Multisearch | Single search |
| --- | --- | --- |
| **Used in** | Ticket feed, Analyses, Blogs, Ideas, Forum | Bettor search, competitions, survivor game |
| **Bettors selected** | Up to 5, shown as chips | 1 |
| **Search history** | Up to 10, own nickname first | Up to 10, without own nickname |
| **Autocomplete** | 10 matches after 3 characters, logged-in only | 10 matches after 3 characters, logged-in only |
| **Active state** | Chip "name + N others" | Selected name |
| **Error states** | Invalid name, not found, limit exceeded | Kept as in production |

Key decisions:

- **Shared behaviour, local data:** one component, connected to the data source of the section where it is placed.
- **Privacy by design:** logged-out visitors type the exact username and get no autocomplete of other users.
- **Low-risk rollout:** in the competitions and the survivor game only the behaviour changed; the existing design stayed.
- **Consistent copy:** one label, "Username", everywhere; unified error messages across language versions.

## 4. Outcome

- **Adoption and reuse:** both components went live across the community, and developers reused them in other sections without new design work.
- **Clear documentation:** every placement now has a defined data source and documented behaviour.
- **Honest trade-off:** in the first few days some users were confused, because they had got used to the old, flawed behaviour. After a short adjustment period, the consistent behaviour paid off.

## 5. Lessons learned

1. **Question the size of the task.** A "simple" fix hid a structural problem; the audit stopped us from polishing the wrong thing.
2. **Validate cheaply.** One scenario in an existing usability test gave solid evidence without a separate study.
3. **Plan the transition, not only the solution.** Next time I would add a short in-app hint at launch.

---

## Appendix: detailed artefacts

### A. Business rules

| ID | Rule |
| --- | --- |
| BR-01 | Multisearch allows up to 5 usernames; filtering starts only after a specific user is selected. |
| BR-02 | Single search allows exactly 1 username. |
| BR-03 | On focus, logged-in users see their search history, max 10 items. In Multisearch placements their own nickname comes first; in Single search placements it does not. |
| BR-04 | Autocomplete starts after 3 characters and shows 10 matches – for logged-in users only. |
| BR-05 | Logged-out visitors must type the exact username; no autocomplete of other users. |
| BR-06 | The data source is defined by the placement; search history is stored centrally in the user profile. |
| BR-07 | Error states: invalid username, user not found, maximum number of users exceeded. |
| BR-08 | The label is "Username" everywhere (the older label "User nickname" was retired); error copy is unified across language versions. |
| BR-09 | In the competitions and the survivor game, the production design stays; only the behaviour changes. |

### B. User stories and acceptance criteria

| # | User story | Acceptance criteria |
| --- | --- | --- |
| US-1 | As a bettor, I want to filter Ticket feed, Analyses, Blogs, Ideas and the Forum by up to 5 bettors, so that I can follow several tipsters at once. | Each selected bettor shows as a chip. A 6th bettor shows the limit error. The active filter shows "name + N others". |
| US-2 | As a logged-in bettor, I want to see my recent searches when I tap the filter, so that I can quickly find bettors I already follow. | Up to 10 items; own nickname first in Multisearch placements. |
| US-3 | As a logged-in bettor, I want suggestions after typing 3 characters, so that I don't have to remember exact usernames. | 10 matches from the data source of the current section. |
| US-4 | As a logged-out visitor, I want to filter by an exact username, so that I can find a bettor I know without seeing other users' data. | No autocomplete. A wrong name shows "Sorry, we couldn't find this username". |
| US-5 | As a competition player, I want to search for one specific player, so that I can find them in the leaderboard quickly. | Only one user can be selected; the production design stays. |

### C. UML models

Three diagrams in strict UML notation, redrawn by me as simplified reconstructions. Object and method names are illustrative, not the real system's. Vector versions (SVG) are in [`/images`](images/).

#### C1. Use case diagram

![Use case diagram](images/use-case-diagram.png)

Actors: *Visitor*, *Logged-in bettor* (generalization of Visitor), and two system actors – *User profile* and *Section data source*.

#### C2. Activity diagram – filtering by username

![Activity diagram](images/activity-diagram.png)

The flow branches on login state, then on component type. Error paths end in flow-final nodes.

<details>
<summary>Diagram as code (Mermaid)</summary>

```mermaid
flowchart TD
    A([Start]) --> B[Tap the username filter]
    B --> C[Move label to top of field]
    C --> D{Logged in?}
    D -->|"[logged in]"| E[Show search history, max 10]
    E --> F[Type 3+ characters]
    F --> G[Show 10 autocomplete suggestions]
    G --> H[Select bettor]
    D -->|"[logged out]"| I[Type exact username]
    H --> J[Validate username]
    I --> J
    J --> K{Valid?}
    K -->|"[not found / invalid]"| L[Show error or empty state]
    L --> X1([Flow ends])
    K -->|"[valid]"| M{Component type?}
    M -->|"[Single search]"| N[Apply filter for one bettor]
    M -->|"[Multisearch]"| O[Add bettor as a chip]
    O --> P{More than 5?}
    P -->|"[yes]"| Q[Show limit error]
    Q --> X2([Flow ends])
    P -->|"[no]"| R[Load content from section data source]
    N --> R
    R --> S["Show active chip: name + N others"]
    S --> Z([End])
```

</details>

#### C3. Sequence diagram – logged-in bettor filters the ticket feed

![Sequence diagram](images/sequence-diagram.png)

`:TicketFeedPage` stands for any placement – each one connects the same component to its own data source.

<details>
<summary>Diagram as code (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor B as Bettor
    participant F as :UsernameFilter
    participant P as :UserProfile
    participant T as :TicketFeedPage
    participant S as :SectionDataSource

    B->>+F: 1: tapFilter()
    opt logged in
        F->>+P: 2: getSearchHistory(userId)
        P-->>-F: history (max 10, own nick first)
    end
    B->>F: 3: typeUsername(text)
    alt logged in and 3+ characters
        F->>+S: 4: findUsers(prefix)
        S-->>-F: 10 suggestions
    else logged out
        F->>+S: 5: findUserExact(username)
        S-->>-F: bettor or not found
    end
    B->>F: 6: selectBettor(username)
    F->>+T: 7: applyFilter(usernames 1..5)
    deactivate F
    T->>+S: 8: getContent(usernames)
    S-->>-T: filtered content
    T-->>-B: results + active chip "name + N others"
```

</details>

---

*Disclaimer: This case study describes my own work and is written from memory. The diagrams are simplified reconstructions made for this portfolio; names, rules and system details are illustrative and do not reflect the company's internal documentation. No original screens, files or user data are included.*
