# Literature Review: FileQuest — A Spatial File Organizer Using a 3D Memory-Palace Interface

**Project:** FileQuest  
**Course:** Object-Oriented Analysis and Design (OOAD)  
**Review date:** 9 December 2026  
**Coverage:** 30 academic publications

## 1. Introduction

FileQuest proposes a desktop interface in which users associate existing local files with positions inside a three-dimensional room. A document might be placed on a study table, a project collection on a bookshelf, or an image on a wall. The intended benefit is to provide recognizable spatial and visual cues for locating information. Files remain in their existing disk locations, while a separate database stores their virtual placements.

The proposed system includes file previews, search that directs the user to a file's position, opening files in their usual applications, and monitoring changes made outside FileQuest. An incoming-file tray, called Lost & Found, accommodates newly detected files. Ghost objects represent files that are no longer available at their expected locations. These are proposed project behaviors, not results demonstrated by the reviewed literature.

FileQuest relates to research in human–computer interaction, personal information management, spatial memory, virtual memory palaces, and navigation. Its broad concept has substantial precedent. Earlier systems already represented documents in spatial workspaces, while memory-palace studies investigated associations between information and locations. The purpose of this review is to establish those foundations, identify conflicting evidence and limitations, and define a defensible direction for FileQuest.

## 2. Review Scope and Approach

This is a focused narrative review of 30 publications, selected for their connection to FileQuest's problem or design. Searches covered spatial document management, 3D desktops, personal file retrieval, the Method of Loci, virtual memory palaces, Worlds-in-Miniature, and gamification. Sources included original papers, publisher abstracts, university repositories, and author-hosted copies.

The collection contains journal articles, conference papers, a conference extended abstract, and conceptual or review papers. Accessible full texts and abstracts were used at different depths; this document does not claim that every publication received an exhaustive full-text appraisal. It is not a systematic review, meta-analysis, or proof of worldwide novelty. Related papers from the same research area are separate publications, but should not automatically be treated as independent replications.

The publications are organized into four groups:

| Research area | References | Purpose in this review |
| --- | --- | --- |
| Spatial interfaces and document organization | [1]–[10] | Establish prior implementations and evidence concerning 2D and 3D interfaces. |
| Personal information management and retrieval | [11]–[18] | Explain organization habits, contextual retrieval, and the continuing role of folders. |
| Memory palaces and spatial learning | [19]–[26] | Examine the cognitive motivation and limits of location-based memory support. |
| Navigation and optional gamification | [27]–[30] | Inform overview controls and evaluate whether game mechanics are appropriate. |

Product descriptions and GitHub projects are not counted among these 30 academic publications. The design implications below are interpretations for FileQuest, not claims that the cited authors evaluated this project.

## 3. Spatial Interfaces and Document Organization

### 3.1 Data Mountain — Robertson et al. (1998)

Data Mountain allowed users to position document thumbnails on an inclined surface in a 3D desktop environment. Its study used 100 web pages and reported retrieval advantages over Internet Explorer's Favorites mechanism [1]. This is a direct precedent for FileQuest's use of remembered document locations. However, the comparison involved web-page representations and an older bookmarking interface. It does not establish superiority over modern file managers, indexed search, or collections containing thousands of files.

### 3.2 The Task Gallery — Robertson et al. (2000)

The Task Gallery organized tasks and application windows as artwork in a virtual gallery. It supported comparison of documents and interaction with existing Windows applications [2]. This work demonstrates that room-like spaces can organize digital activity without requiring every application to be redesigned. Its emphasis was task and window management rather than persistent local-file references. For FileQuest, it motivates grouping related work spatially while retaining access through normal applications.

### 3.3 BumpTop — Agarawala and Balakrishnan (2006)

BumpTop explored a physical desktop metaphor using document objects, simulated physics, and piles. Users could drag and toss objects and organize them through interactions designed particularly for pen input [3]. It is strong prior work for FileQuest's physical-object metaphor. The paper does not validate FileQuest's particular workflow or performance targets. It also suggests a design question: which physical behaviors help organization, and which merely introduce extra interaction?

### 3.4 WebBook and Web Forager — Card, Robertson, and York (1996)

WebBook represented collections of web pages as interactive books, while Web Forager placed books and other objects within a hierarchical 3D workspace [4]. These designs closely relate to FileQuest's use of shelves and recognizable containers. They establish that books and spatial workspaces are established information-interface metaphors. Their web-oriented scope differs from synchronizing references to files on disk, leaving FileQuest responsible for evaluating its own filesystem integration.

### 3.5 PadPrints — Hightower et al. (1998)

PadPrints created a graphical, zoomable history of visited web pages. Its usability studies found benefits when users returned to previously visited pages [5]. The relevant principle is that recognizable visual context can support finding information again. FileQuest could apply this through previews or an overview of placements. Nevertheless, browser history and freely arranged local files are different tasks, so the reported improvement should not be transferred directly to FileQuest.

### 3.6 Pad++ — Bederson and Hollan (1994)

Pad++ introduced a zooming graphical interface for exploring alternatives to conventional window and icon interaction [6]. It provides an important comparison for FileQuest: spatial organization can be implemented through a zoomable surface without requiring first-person movement. A zoomable overview may help users manage large collections. This paper therefore informs navigation design and possible comparison interfaces rather than demonstrating that a 3D room is necessary for file retrieval.

### 3.7 The Pile Metaphor — Mander, Salomon, and Wong (1992)

This study examined how people informally organize documents and developed a pile-based desktop interface. Piles complemented folders by allowing temporary grouping without immediate formal classification [7]. FileQuest's Lost & Found tray can be interpreted as a similar accommodation for unorganized incoming items. The original work does not establish that a tray will remain useful at scale; FileQuest must assess how users process its contents and prevent neglected items from accumulating.

### 3.8 Evaluating Spatial Memory in Two and Three Dimensions — Cockburn and McKenzie (2004)

Cockburn and McKenzie compared spatial memory in computer interfaces and physical arrangements. Their experiments found no significant advantage for the tested 3D computer interfaces over 2D alternatives [8]. This challenges any general claim that additional depth improves memory. For FileQuest, stable placement, recognizable previews, and meaningful grouping may be valuable independently of 3D. A 2D spatial comparison would help determine whether the room representation provides an additional benefit.

### 3.9 Revisiting 2D vs 3D — Cockburn (2004)

This experiment revisited a previous result favoring 3D while controlling additional factors. It found that three-dimensional perspective effects in the tested monocular static displays did not improve spatial memory [9]. The study is distinct from the preceding publication, but belongs to closely related research. It reinforces the need to evaluate FileQuest's actual interactions rather than infer success from visual depth alone. Its static-display setting also limits conclusions about interactive rooms.

### 3.10 Rooms — Henderson and Card (1986)

Rooms divided a user's workspace into multiple virtual workspaces to reduce the effort of repeatedly rearranging windows on a limited display [10]. It provides an early foundation for separating digital work by activity or context. These workspaces were not immersive 3D rooms. For FileQuest, the useful connection is organizing different projects into distinct spaces, while ensuring that users can locate and switch between them without excessive navigation.

## 4. Personal Information Management and Retrieval

### 4.1 Desk Organization — Malone (1983)

Malone's interviews showed that desk organization serves both retrieval and reminding functions. The work also identified the cognitive difficulty of classifying documents and discussed spatial piles alongside formal files [11]. This supports examining why a user places a document somewhere, not merely recording its coordinates. In FileQuest, a document on a desk might indicate pending work. However, these observations about physical offices do not directly demonstrate the effectiveness of a virtual room.

### 4.2 Finding and Reminding — Barreau and Nardi (1995)

Barreau and Nardi synthesized studies of electronic file organization. Users often relied on location-based finding, avoided elaborate filing schemes, and used placement to remind themselves of work [12]. This closely matches FileQuest's intended retrieval cues. The findings also caution against treating file organization solely as archival storage. Because the studies concerned earlier computing environments, they should motivate present-day evaluation rather than be presented as universal descriptions of current users.

### 4.3 Cross-Tool Personal Information Management — Boardman and Sasse (2004)

Boardman and Sasse studied files, email, and bookmarks together, including longitudinal observations for some participants. They found varied organization strategies within and across tools [13]. This suggests that FileQuest should accommodate existing habits instead of requiring complete adoption of a new system. It also motivates observing use over time: users' arrangements may evolve, and initial enthusiasm for a spatial interface may differ from sustained practical use.

### 4.4 Stuff I've Seen — Dumais et al. (2003)

Stuff I've Seen combined a unified index of previously encountered information with contextual search cues. Its evaluation identified time and people as useful retrieval cues [14]. The implication for FileQuest is that position should be one retrieval route among several. Filename search, previews, and potentially dates can complement remembered locations. The system studied information retrieval rather than a 3D room, so it primarily informs FileQuest's search component.

### 4.5 Keeping Found Things Found — Jones, Bruce, and Dumais (2001)

This observational study examined how people saved web information for reuse. Participants employed diverse methods, some of which retained reminders and explanations of relevance more effectively than ordinary bookmarks [15]. For FileQuest, preserving why an item matters may be as useful as preserving where it appears. Spatial grouping or optional labels could express that context. The study concerns web information and does not directly test local-file placement.

### 4.6 Don't Take My Folders Away! — Jones et al. (2005)

This CHI extended-abstract paper examined project-related organization and found that folder structures could represent users' understanding of projects and their components [16]. Folders therefore serve purposes beyond later retrieval. This supports FileQuest's proposed decision to retain existing disk organization. The virtual arrangement should offer another useful view while respecting the meaning already encoded in folder structures. The paper is a short publication and should be identified as such in the review.

### 4.7 Search Improvements and Navigation Preference — Bergman et al. (2008)

Bergman and colleagues investigated whether improved desktop search changed personal-file retrieval habits. They found a continuing preference for navigation in the studied settings, with search often used when location was forgotten [17]. This supports FileQuest's combination of spatial navigation and a search fallback. It does not establish that virtual navigation will outperform folder navigation, and its findings should be interpreted in relation to the search systems and participants studied.

### 4.8 Orienteering in Directed Search — Teevan et al. (2004)

Teevan and colleagues observed users locating information through small contextual steps rather than always issuing a direct keyword query [18]. This behavior, described as orienteering, is relevant to following familiar landmarks or project groupings in FileQuest. It also suggests evaluating requests where users remember an item's purpose but not its name. The paper does not imply that longer navigation is inherently desirable; context must justify the interaction effort.

## 5. Memory Palaces and Spatial Learning

### 5.1 Building a Memory Palace in Minutes — Legge et al. (2012)

Legge and colleagues compared the Method of Loci using familiar conventional environments and briefly learned virtual environments. Virtual environments could support the mnemonic comparably under the study conditions [19]. This motivates allowing FileQuest users to learn a new room rather than requiring a replica of a familiar physical space. However, the task involved serial recall of words. Remembering and opening files is a different activity requiring its own evaluation.

### 5.2 Immersion and Recall — Krokos, Plaisant, and Varshney (2019)

This study compared memory-palace use through a head-mounted display and a desktop display. Forty participants performed face-memory tasks, with higher average recall accuracy in the headset condition [20]. The study supports investigating the role of immersion, but FileQuest is proposed as a desktop application. It would be inappropriate to use these results as evidence that FileQuest outperforms conventional folders or as a predicted percentage improvement in file retrieval.

### 5.3 Explicit Object–Location Binding — Reggente et al. (2020)

Reggente and colleagues investigated a virtual Method of Loci implementation in which one group could explicitly fix objects in place. That group subsequently recalled more objects than the comparison group [21]. This is especially relevant to FileQuest's deliberate placement interaction. A design implication is to examine whether user-controlled placement creates stronger associations than automatic arrangement. The evidence concerns object recall, not persistent file management or external file changes.

### 5.4 Awareness of the Method of Loci — Huttner, Qian, and Robra-Bissantz (2019)

Huttner and colleagues investigated whether users needed explicit awareness of the Method of Loci before using a virtual memory palace. Their results suggested that lack of such awareness did not reduce memory performance in their setting [22]. This informs FileQuest's onboarding: users may be introduced through practical placement tasks rather than a lengthy explanation of memory theory. It does not eliminate the need to teach controls or explain filesystem behavior.

### 5.5 Optimized Virtual Memory-Palace Design — Moll and Sykes (2023)

Moll and Sykes developed and evaluated an immersive memory palace intended to make the Method of Loci easier to learn and use. Their feasibility study reported improvements on the examined word-memory tasks [23]. The work highlights interaction and environmental design as meaningful variables. Its immersive setup and pre/post memory tasks differ from FileQuest's proposed desktop workflow. The findings therefore inform design questions rather than establish expected file-retrieval gains.

### 5.6 Mnemosyne — Vindenes, Ortiz de Gortari, and Wasson (2018)

Mnemosyne allowed users to create personalized virtual memory palaces by navigating and placing memory cubes. Its pilot study suggested that spatial reasoning ability affected how much users benefited [24]. This supports examining individual differences in FileQuest's evaluation. Users unfamiliar with 3D movement may need alternative controls or an overview. The pilot's limited scope means it should not be treated as proof that personalized memory palaces benefit every user.

### 5.7 Memory Palaces in Everyday Study — Vindenes and Wasson (2023)

Vindenes and Wasson investigated virtual memory-palace use over eight weeks with ten participants. Their qualitative study examined how users developed and integrated these environments into existing study routines [25]. This extends the discussion beyond immediate laboratory performance. For FileQuest, it motivates observing maintenance effort, continued use, and changing arrangements. It does not supply a controlled estimate of file-retrieval improvement.

### 5.8 Worlds-in-Miniature and Recognition — Lee and Lee (2025)

Lee and Lee evaluated a virtual memory palace with and without a miniature overview that also supported instant movement. Their experiment with 40 participants reported recognition-memory benefits and included delayed assessments [26]. This is relevant to an overview map and quick navigation in FileQuest. The study used image recognition in VR, however, so its findings do not demonstrate that desktop search-to-location behavior improves file retrieval.

## 6. Navigation and Optional Gamification

### 6.1 Interactive Worlds-in-Miniature — Stoakley, Conway, and Pausch (1995)

This paper introduced a miniature representation of a virtual environment for navigation, object selection, and manipulation [27]. It offers a design foundation for managing FileQuest placements from an overview rather than requiring close-up movement for every operation. Its evaluation included informal user observations. The work should therefore be used as an interaction precedent, not as quantitative evidence for FileQuest's usability or memory benefits.

### 6.2 A Design Space for Worlds-in-Miniature — Danyluk et al. (2021)

Danyluk and colleagues analyzed Worlds-in-Miniature and organized their designs into dimensions including scale, abstraction, geometry, and reference frame [28]. This framework can help compare alternative overview interfaces for FileQuest. For example, an overview might preserve room geometry or show a simplified arrangement. The paper contributes a design framework rather than a direct evaluation of file management, so its role is to structure design choices.

### 6.3 Defining Gamification — Deterding et al. (2011)

Deterding and colleagues defined gamification in terms of applying game-design elements in non-game contexts [29]. This distinction matters for FileQuest: a navigable 3D room alone does not establish a gamification contribution. If the project includes quests, progress feedback, or rewards, the report should explain their intended purpose. If those mechanics are outside the implemented scope, spatial file organizer is the more precise description.

### 6.4 Evidence on Gamification — Hamari, Koivisto, and Sarsa (2014)

Hamari and colleagues reviewed empirical gamification research and reported that outcomes depend strongly on context and users [30]. This supports treating engagement benefits as hypotheses. For FileQuest, optional challenges might encourage initial exploration or organization, but should be evaluated separately from retrieval performance. A user spending more time in the application could indicate engagement or unnecessary effort; increased use alone would not establish productivity improvement.

## 7. Synthesis of the Literature

### 7.1 Spatial File Organization Has Substantial Prior Work

Data Mountain, BumpTop, Web Forager, and The Task Gallery demonstrate that spatial arrangements, physical metaphors, and 3D workspaces are established approaches [1]–[4]. FileQuest should therefore acknowledge these predecessors. Its contribution can lie in its particular implementation, integration with existing files, treatment of external changes, and evaluation of a clearly defined workflow. A different technology stack alone does not demonstrate a new interaction concept.

### 7.2 Location, Context, and Visual Recognition Can Complement Search

Research on desk organization, electronic filing, and orienteering indicates that remembered locations and contextual cues can contribute to retrieval and reminders [11], [12], [18]. Stuff I've Seen demonstrates a complementary approach based on indexed search and contextual cues [14]. Together, these studies motivate a hybrid interface: FileQuest should let users browse a familiar location when useful and search when a location is unknown or forgotten.

### 7.3 Three Dimensions Are a Hypothesis to Test

The evidence does not support a blanket claim that 3D is superior. Some spatial interfaces produced benefits against specific comparison systems, while controlled studies did not find advantages from adding depth or perspective in their tested settings [1], [8], [9]. A FileQuest evaluation should distinguish the effects of stable placement and previews from the effects of the 3D room itself. Comparing only against an unfamiliar or poorly configured baseline would weaken the conclusions.

### 7.4 Memory Recall and File Retrieval Are Different Outcomes

Memory-palace experiments often use words, faces, or images [19]–[26]. File retrieval additionally requires identifying the correct item, navigating or searching, handling duplicate-looking files, and opening the intended version. An improvement in recall on a laboratory task cannot be reported as an improvement in FileQuest's productivity. The project needs measures appropriate to its actual use.

### 7.5 Maintenance and Sustained Use Matter

Personal information management involves changing tasks and evolving organization strategies [13], [16]. Longer-term memory-palace research also highlights use within existing routines [25]. FileQuest's value therefore depends partly on the effort required to maintain its spatial organization. Initial placement, later rearrangement, and responses to external changes should be included in evaluation rather than treated as invisible costs.

### 7.6 Gamification Is a Separate Design Decision

Gamification literature supports defining concrete mechanics and assessing their effects in context [29], [30]. For FileQuest, game mechanics should have an explicit purpose, such as helping users learn controls or process an incoming-file tray. They should not be assumed necessary for spatial retrieval. The current project can be evaluated meaningfully without adding a reward system.

## 8. Research Gap and FileQuest's Proposed Contribution

This review does not establish an entirely unexplored field. It identifies a bounded question that FileQuest can investigate:

> Can a desktop interface combining stable, user-controlled spatial placement, file previews, and search help users retrieve familiar local files after a delay, while preserving existing folder structures and remaining understandable when files change externally?

The proposed contribution is the design, implementation, and evaluation of this combination. The literature reviewed here does not by itself validate FileQuest's ghost-object behavior, incoming-file tray, filesystem-reference strategy, or performance targets. Their usefulness and reliability must be demonstrated within the project. This is a project-level research opportunity, not a claim that no other system has similar features.

| Proposed contribution | Relation to prior work | Evidence FileQuest would need |
| --- | --- | --- |
| Stable placements for existing files | Builds on spatial document organization [1], [3]. | Demonstrate persistence and evaluate delayed retrieval. |
| Spatial browsing combined with search | Combines location-based finding with contextual retrieval [12], [14], [18]. | Compare retrieval time, success, and preferred retrieval routes. |
| Preserving existing disk organization | Respects the project meaning carried by folders [16]. | Verify that ordinary placement does not alter source files or paths. |
| Handling external additions, moves, renames, and deletions | Addresses a concrete integration concern in the proposed workflow. | Test reference consistency and whether users understand resulting states. |
| Overview and quick navigation | Draws on zoomable interfaces and miniature worlds [6], [26]–[28]. | Measure navigation effort and usability with growing collections. |
| Optional game mechanics | Draws on contextual gamification research [29], [30]. | Evaluate motivation separately from speed, errors, and effort. |

### 8.1 Identified Research Gaps (G1–G6)

The following six gaps are derived from the reviewed literature and use the same identifiers as the FileQuest IPR presentation. They describe bounded research and implementation opportunities, not claims that no prior system has addressed similar problems. FileQuest's proposed responses require implementation verification and, where applicable, user evaluation.

| ID | Research gap | Basis in the reviewed literature | FileQuest's proposed response |
| --- | --- | --- | --- |
| **G1** | Practical application of memory palaces to local-file retrieval | Memory-palace studies [19]–[26] primarily investigate recall, recognition, or study routines rather than the complete workflow of finding and opening existing local files. | Associate actual local files with memorable positions in a 3D environment. |
| **G2** | Persistent, user-controlled spatial organization | Spatial document placement [1], [3] and explicit object–location binding [21] provide precedents, but do not establish the reliability or delayed-retrieval benefits of FileQuest's persistent local-file placement workflow. | Store file-to-position associations separately in SQLite and retain user-selected placements across sessions. |
| **G3** | Integration of spatial organization with existing folder hierarchies | Web-oriented spatial workspaces [4] differ from local-file integration; studies of personal organization [13], [16] motivate preserving existing folder structures and habits. | Add a spatial metadata layer without moving original files or changing their paths during placement. |
| **G4** | Synchronization with external filesystem changes | Task and web workspaces [2], [4] and evolving organization habits [13] motivate integration, but the reviewed evidence does not establish FileQuest's handling of external file changes. | Monitor external additions, moves, renames and deletions, updating references or availability states as appropriate. |
| **G5** | Preservation of spatial context when files become unavailable | Sections 8 and 9 of this review identify missing-file handling as a project-level integration concern; the reviewed studies do not directly validate ghost-object behavior. | Retain a Ghost File at its remembered position when the source becomes unavailable, without implying recovery of deleted content. |
| **G6** | Integration of spatial browsing with conventional search | Location-based finding, contextual search, navigation preferences and orienteering [12], [14], [17], [18] motivate combining retrieval routes, but do not establish the effectiveness of FileQuest's search-to-location workflow. | Combine spatial browsing with filename search that directs users to placements and allows opening the original file. |

### 8.2 Verification of Gap Coverage

G1 and G6 require retrieval studies comparing success, time and navigation behavior against appropriate baselines. G2 requires persistence checks and delayed-retrieval evaluation. G3 requires verification that placement leaves source files and paths unchanged. G4 requires tests of external filesystem events and reference consistency. G5 requires tests of missing-file states and whether users correctly understand them. These checks complement the evaluation plan in Section 10; the gap labels indicate intended coverage, not demonstrated effectiveness.

## 9. Design Implications

The following recommendations are interpretations of the reviewed work for FileQuest:

1. **Keep placements predictable.** Avoid unexplained automatic movement that would invalidate a user's remembered arrangement.
2. **Retain search and normal file access.** Spatial browsing should coexist with familiar ways of retrieving and opening files.
3. **Use recognizable cues.** Previews, labels, and distinctive landmarks should help distinguish items without requiring unnecessary movement.
4. **Reduce navigation effort.** Investigate direct selection, an overview, and quick movement instead of requiring users to walk to every item.
5. **Preserve source-file organization.** Treat virtual placement as metadata and distinguish it clearly from an operation that changes a real file.
6. **Make missing-file states understandable.** A ghost object should indicate an unavailable reference; it must not imply that deleted content can be restored when it cannot.
7. **Support variation between users.** Evaluate users with different levels of familiarity with 3D controls and provide accessible alternatives where practical.
8. **Avoid overstating performance.** Treat 60 FPS, 15 ms search, and support for 10,000 files as engineering targets until measured under specified conditions.

## 10. Suggested Evaluation

### 10.1 Research Questions

- **RQ1:** How does FileQuest affect successful retrieval time compared with conventional folder navigation and search?
- **RQ2:** How well do users retrieve previously organized files after a delay?
- **RQ3:** Does a 3D room provide an advantage over a 2D spatial interface with comparable previews and search?
- **RQ4:** How much effort is required to create and maintain the spatial arrangement?
- **RQ5:** Do users correctly understand changes caused by external file operations?

### 10.2 Study Design

A feasible project study would ask participants to organize comparable file collections and complete retrieval tasks using FileQuest and a conventional file manager. If practical, a 2D spatial condition should be included. Interface order should be counterbalanced, with comparable but different file sets to reduce learning effects. Participants should receive sufficient practice with each interface.

Tasks should include finding an item by its exact name, finding it from a description of its purpose, and returning to a file after a delay. An initial session and a follow-up several days later would distinguish immediate recognition from retained knowledge. The selected delay, participant characteristics, sample size, and task construction should be reported explicitly. A small classroom study should be described as exploratory rather than broadly conclusive.

### 10.3 Measures

| Measure | What it helps assess |
| --- | --- |
| Successful retrieval time | Speed of finding the correct item. |
| Success rate, incorrect selections, and timeouts | Reliability as well as speed. |
| Initial organization time | Cost of creating the spatial arrangement. |
| Delayed retrieval performance | Whether any advantage persists after time away. |
| Navigation and search usage | How participants actually use the available routes. |
| Perceived effort and usability feedback | Whether the interface is comfortable and understandable. |
| Maintenance effort after external changes | Cost of keeping the virtual arrangement useful. |

### 10.4 Engineering Verification

Usability results should be separated from software benchmarks. Engineering checks should cover placement persistence, opening the correct source file, safe handling of missing paths, external rename/move/delete events, and preservation of file contents during metadata-only operations. Rendering and search benchmarks should specify hardware, dataset size, visible-object count, preview settings, and whether search timing includes indexing. User-study results cannot establish support for 10,000 files unless that capacity is also tested.

## 11. Conclusion

The reviewed literature provides a substantial foundation for FileQuest while limiting the novelty claims it can reasonably make. Spatial document layouts, virtual workspaces, physical desktop metaphors, and memory-palace interfaces have already been investigated. Research on personal information management supports the relevance of location, context, and reminders, but studies comparing 2D and 3D interfaces show that depth alone does not guarantee better performance.

FileQuest is best positioned as a practical investigation of spatial retrieval for existing local files. Its contribution should be supported by a working implementation and evidence concerning retrieval, organization effort, persistent placements, and behavior when files change externally. This would establish what the proposed system accomplishes without assuming that a visually engaging interface necessarily improves productivity.

## 12. References

The numbers below correspond to the citations in the review. Journal-volume years are used where applicable; earlier online-publication dates are noted. Links lead to publisher pages, institutional repositories, or accessible paper copies. Author lists are abbreviated with “et al.” for selected multi-author papers; this is a compact project bibliography, not a claim of strict APA or IEEE formatting.

1. Robertson, G., Czerwinski, M., Larson, K., Robbins, D., Thiel, D., & van Dantzich, M. (1998). **Data Mountain: Using Spatial Memory for Document Management.** UIST. [Paper](https://www.microsoft.com/en-us/research/wp-content/uploads/1998/01/p153-robertson.pdf).

2. Robertson, G., et al. (2000). **The Task Gallery: A 3D Window Manager.** CHI. [Paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2000/01/taskgallery-submitted.pdf).

3. Agarawala, A., & Balakrishnan, R. (2006). **Keepin' It Real: Pushing the Desktop Metaphor with Physics, Piles and the Pen.** CHI. [Paper](https://www.dgp.toronto.edu/~ravin/papers/chi2006_bumptop.pdf).

4. Card, S. K., Robertson, G. G., & York, W. (1996). **The WebBook and the Web Forager: An Information Workspace for the World-Wide Web.** CHI. [Paper](https://chi1996.acm.org/proceedings/papers/Card/skc1txt.html).

5. Hightower, R. R., Ring, L. T., Helfman, J. I., Bederson, B. B., & Hollan, J. D. (1998). **Graphical Multiscale Web Histories: A Study of PadPrints.** ACM Hypertext. [Paper](https://www.cs.umd.edu/projects/hcil/pad%2B%2B/papers/hypertext-98-padprints/index.html).

6. Bederson, B. B., & Hollan, J. D. (1994). **Pad++: A Zooming Graphical Interface for Exploring Alternate Interface Physics.** UIST. [Paper](https://www.cs.umd.edu/projects/hcil/pad%2B%2B/papers/uist-94-pad/uist-94-pad.pdf).

7. Mander, R., Salomon, G., & Wong, Y. Y. (1992). **A “Pile” Metaphor for Supporting Casual Organization of Information.** CHI. [Paper](https://www.cs.columbia.edu/~feiner/courses/csw4170/resources/p627-mander.pdf).

8. Cockburn, A., & McKenzie, B. (2004). **Evaluating Spatial Memory in Two and Three Dimensions.** International Journal of Human-Computer Studies, 61(3), 359–373. [Paper](https://www.csse.canterbury.ac.nz/andrew.cockburn/papers/ijhcs2D3D.pdf).

9. Cockburn, A. (2004). **Revisiting 2D vs 3D Implications on Spatial Memory.** Australasian User Interface Conference, 25–32. [Repository](https://ir.canterbury.ac.nz/items/b74c02ef-4467-4eea-aaa8-67813f9899bc/full).

10. Henderson, D. A., Jr., & Card, S. K. (1986). **Rooms: The Use of Multiple Virtual Workspaces to Reduce Space Contention in a Window-Based Graphical User Interface.** ACM Transactions on Graphics, 5(3), 211–243. [DOI](https://doi.org/10.1145/24054.24056).

11. Malone, T. W. (1983). **How Do People Organize Their Desks? Implications for the Design of Office Information Systems.** ACM Transactions on Office Information Systems, 1(1), 99–112. [Paper](https://simson.net/ref/1983/Malone_Desks.pdf).

12. Barreau, D., & Nardi, B. A. (1995). **Finding and Reminding: File Organization from the Desktop.** ACM SIGCHI Bulletin, 27(3), 39–43. [Article](https://homepages.cwi.nl/~steven/sigchi/bulletin/1995.3/barreau.html).

13. Boardman, R., & Sasse, M. A. (2004). **“Stuff Goes into the Computer and Doesn't Come Out”: A Cross-Tool Study of Personal Information Management.** CHI, 583–590. [Repository](https://discovery.ucl.ac.uk/id/eprint/13438/).

14. Dumais, S., Cutrell, E., Cadiz, J. J., Jancke, G., Sarin, R., & Robbins, D. C. (2003). **Stuff I've Seen: A System for Personal Information Retrieval and Re-Use.** SIGIR. [Paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/gavinj-siscore-sigir2003-final.pdf).

15. Jones, W., Bruce, H., & Dumais, S. (2001). **Keeping Found Things Found on the Web.** CIKM, 119–126. [Publication](https://www.microsoft.com/en-us/research/publication/keeping-found-things-found-web/).

16. Jones, W., Phuwanartnurak, A. J., Gill, R., & Bruce, H. (2005). **Don't Take My Folders Away! Organizing Personal Information to Get Things Done.** CHI Extended Abstracts, 1505–1508. [DOI](https://doi.org/10.1145/1056808.1056952).

17. Bergman, O., Beyth-Marom, R., Nachmias, R., Gradovitch, N., & Whittaker, S. (2008). **Improved Search Engines and Navigation Preference in Personal Information Management.** ACM Transactions on Information Systems, 26(4). [DOI](https://doi.org/10.1145/1402256.1402259).

18. Teevan, J., Alvarado, C., Ackerman, M. S., & Karger, D. R. (2004). **The Perfect Search Engine Is Not Enough: A Study of Orienteering Behavior in Directed Search.** CHI, 415–422. [Publication](https://www.microsoft.com/en-us/research/publication/perfect-search-engine-not-enough-study-orienteering-behavior-directed-search/).

19. Legge, E. L. G., Madan, C. R., Ng, E. T., & Caplan, J. B. (2012). **Building a Memory Palace in Minutes: Equivalent Memory Performance Using Virtual versus Conventional Environments with the Method of Loci.** Acta Psychologica, 141(3), 380–390. [DOI](https://doi.org/10.1016/j.actpsy.2012.09.002).

20. Krokos, E., Plaisant, C., & Varshney, A. (2019; first published online 2018). **Virtual Memory Palaces: Immersion Aids Recall.** Virtual Reality, 23, 1–15. [Article](https://link.springer.com/article/10.1007/s10055-018-0346-3).

21. Reggente, N., Essoe, J. K. Y., Baek, H. Y., & Rissman, J. (2020; first published online 2019). **The Method of Loci in Virtual Reality: Explicit Binding of Objects to Spatial Contexts Enhances Subsequent Memory Recall.** Journal of Cognitive Enhancement, 4, 12–30. [Article](https://link.springer.com/article/10.1007/s41465-019-00141-8).

22. Huttner, J.-P., Qian, Z., & Robra-Bissantz, S. (2019). **A Virtual Memory Palace and the User's Awareness of the Method of Loci.** European Conference on Information Systems. [Paper](https://aisel.aisnet.org/ecis2019_rp/7/).

23. Moll, B., & Sykes, E. (2023; first published online 2022). **Optimized Virtual Reality-Based Method of Loci Memorization Techniques through Increased Immersion and Effective Memory Palace Designs: A Feasibility Study.** Virtual Reality, 27, 941–966. [Article](https://link.springer.com/article/10.1007/s10055-022-00700-z).

24. Vindenes, J., Ortiz de Gortari, A., & Wasson, B. (2018). **Mnemosyne: Adapting the Method of Loci to Immersive Virtual Reality.** Augmented Reality, Virtual Reality, and Computer Graphics, 205–213. [Paper](https://link.springer.com/chapter/10.1007/978-3-319-95270-3_16).

25. Vindenes, J., & Wasson, B. (2023). **Constructing Hermeneutical Relations: A Postphenomenological Inquiry into Immersive VR Memory Palaces.** Virtual Reality, 27, 3239–3258. [Article](https://link.springer.com/article/10.1007/s10055-023-00868-y).

26. Lee, J., & Lee, K. H. (2025). **Enhancing Recognition Memory in Virtual Memory Palaces Using Worlds-in-Miniature.** Applied Sciences, 15(5), 2304. [Article](https://doi.org/10.3390/app15052304).

27. Stoakley, R., Conway, M. J., & Pausch, R. (1995). **Virtual Reality on a WIM: Interactive Worlds in Miniature.** CHI, 265–272. [Paper](https://www.cise.ufl.edu/research/lok/teaching/ve-s07/papers/wim.htm).

28. Danyluk, K., Ens, B., Jenny, B., & Willett, W. (2021). **A Design Space Exploration of Worlds in Miniature.** CHI. [Publication](https://research.monash.edu/en/publications/a-design-space-exploration-of-worlds-in-miniature/).

29. Deterding, S., Dixon, D., Khaled, R., & Nacke, L. (2011). **From Game Design Elements to Gamefulness: Defining “Gamification”.** Academic MindTrek. [Publication](https://researcher.itu.dk/p/en/research-outputs/from-game-design-elements-to-gamefulness-defining-gamification).

30. Hamari, J., Koivisto, J., & Sarsa, H. (2014). **Does Gamification Work?—A Literature Review of Empirical Studies on Gamification.** Hawaii International Conference on System Sciences, 3025–3034. [Publication](https://researchportal.tuni.fi/en/publications/does-gamification-work-a-literature-review-of-empirical-studies-o/).
