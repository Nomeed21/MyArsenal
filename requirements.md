# MyArsenal requirements

**Draft for v0.1** · [Project overview](README.md) · [Figma dashboard](image-1.png)

## 1. Goal and scope

- **Primary user** — People who wants to track their skills and habits with documentation and portfolio maker
- **What should they be able to do in one visit?** — There are two users that can visit the sites which are the viewers and the owner. A viewer can see the skills and habits the owner makes public. An owner can list all their existing skills and habits with an option to provide proof or evidence that they have such skills or habits. 
- **How will you know the app helped after a week?** — The system have a roadmap feature indicating steps to earned a certain skills. If a user keep having new skills through using it, it will prove that it's helpful.

| First release | Save for later |
| --- | --- |
| Dashboard, skill management, habit check-ins, visible progress, local saving | Detailed documentation, custom roadmaps, resume builder, public portfolio |

## 2. Dashboard

| Situation | What the user sees or can do |
| --- | --- |
| First visit with no entries | Empty Field  below skills and habits: "Add a new skills/habits +" |
| Returning visit with saved entries | Continue roadmap(if existing). Existing skills |
| Select **Add an entry** | Input name, description, and optional documentation/proof |
| Open a skill card by mouse, keyboard, or touch | See description with a small pop-up while hovering and if clicked, will direct to documentaiton |
| Complete a habit/skill | will be included on the list |

Which profile details and goals does the user enter? Which counts or summaries does the app calculate?

details about how they want to describe themselves, and their short and long term goals for their career. The summaries will be developed on later version but the purpose of it is to summarize the existing skills and habits to provide a brief description on the user.

## 3. Skills

- **Required and optional fields** — Required fields are the name of the skills and its description. Documentation and proof are optional
- **How to distinguish a current skill from a learning goal** — The user should have a confidence when entering a current skill for this to be effective and when they think they'll still not ready they can use the roadmap tab 
- **Who sets proficiency and when it changes** — Users (AI is optional)
- **What counts as evidence and whether it is required** — Proof like screenshot and pictures it is optional but highly recommended
- **What happens to linked evidence when a skill is deleted** — It will also get deleted

## 4. Habits and progress

- **Required and optional fields** — Required fields are the name of the skills and its description. Documentation and proof are optional. There is also an optional field to set like days per week on doing the habits. 
- **Supported schedules** — Github like where there is boxes of consistencies for every habit when you hover on it
- **What counts as a completion and when a new day starts** — The user will set a minimum and if they reach that minimum it will be considered as a completion and a new day starts at the next day. The user can also edit past days if ever they can''t update it but still did.
- **How to correct an accidental check-in** — The user can freely edit EVERYTHING in the app.
- **How to calculate and display consistency** — Github like

**Try your rule.** A user schedules bass practice for Monday, Wednesday, and Friday. They practice on Monday and Friday. What should the dashboard show on Sunday?

Since the user did not schedule the bass practice, it will have a default banner on the top below the about self banner. The default banner contains suggestions on what to do like existing roadmaps or habits that did not get logged based on the minimum.

## 5. Saving and validation

| Decision | Expected behavior |
| --- | --- |
| Where entries are stored and what survives a refresh | entries are stored in a cloud database but for now it saves locally |
| A required field is blank | indicate it |
| An entry has the same name as an existing one | Notify users that a duplicate is found |
| The app cannot save a change | retry and save on the browser locally |

## 6. Acceptance tests

Check each box only after verifying the behavior in the app.

- [ ] Starting with no skills, I add Python. One card appears and the skill count changes from 0 to 1.
- [ ] I rename Python. The same card updates and the count stays at 1.
- [ ] I delete my only skill. The count returns to 0 and the empty state appears.
- [ ] I mark a daily habit complete twice on the same day. Only one completion counts.
- [ ] I undo today's check-in. Yesterday's record stays unchanged.
- [ ] I refresh the page. My saved skills and habit history are still visible.
- [ ] I can open skill details using only a keyboard and also by tapping on a ph
- [ ] Given TBD, when I do TBD, I see TBD.
