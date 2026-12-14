# <font color='#1d4ed8'>Lecture Script: Chain Three Systems into One n8n Pipeline</font>

## <font color='blue'>Agenda</font>

The lecture runs as four topics. Each topic ends with a quiz.

| Topic | What we do | Learning objectives covered | Minutes |
|:-:|:--|:--|:-:|
| 1 | Plan the chain on paper | Design a multi-step automation for a stated manual business process | 25 |
| 2 | Map fields between services | Configure the field mapping between two connected services in a workflow | 20 |
| 3 | Branch on the AI answer | Implement conditional branching in a workflow using a filter or router node | 40 |
| 4 | Test before going live | Test a workflow against sample data before enabling it on live events | 25 |
| — | Closing: Outcome & Summary | | 10 |
| | **Total** | | **120** |

> <font color="red">**🎯 Instructor Note**</font> Pace: Topic 3 is the longest. Use n8n Cloud; keep Make as the fallback.

---

## <font color='blue'>Scenario</font>

A Cult.fit-style fitness chain gets trial-class enquiries through a Google Form. Staff copy each one into a sheet and email by hand. Replies take up to two days.

| Name | Email | Goal | Type |
|:--|:--|:--|:--|
| Anita | anita@mail.test | Lose weight | Individual |
| Rohan | (blank) | Yoga | Individual |
| Zenix Tech | hr@zenix.test | Staff wellness | Corporate |
| Meera | meera@mail.test | Strength | Individual |

> <font color="red">**🎯 Instructor Note**</font> The company is only the setting; the people and emails are invented.

---

## <font color='blue'>Problem Statement</font>

A corporate enquiry waits two days in the same queue as a single trial class. One enquiry with no email gets a failed reply that nobody sees.

> <font color='purple'>**How do we route each enquiry to the right reply without copying by hand?**</font>

> <font color="red">**🎯 Instructor Note**</font> Poll: "Which of the four rows should not get the normal reply?" Give learners 30 seconds to respond in chat. Reveal the answer in the Closing.

---

## <font color='blue'>What We Will Use</font>

| Term | Plain meaning |
|:--|:--|
| **Trigger** | The event that starts the workflow |
| **Node** | One step on the n8n canvas |
| **Mapping** | Which field goes into which box |
| **Router** | A node that sends data down different paths |
| **Test run** | A trial on sample data |

---

## <font color='blue'>How: Walking Through the Enquiry Pipeline</font>

```mermaid
flowchart LR
    A["Topic 1<br>Plan"] --> B["Topic 2<br>Mapping"]
    B --> C["Topic 3<br>Branching"]
    C --> D["Topic 4<br>Testing"]
    D --> E["Closing<br>Go live"]
    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#dcfce7,stroke:#16a34a
    style C fill:#fef3c7,stroke:#d97706
    style D fill:#ede9fe,stroke:#7c3aed
    style E fill:#fee2e2,stroke:#dc2626
```

---

## <font color='blue'>Topic 1: Plan the Chain</font> `25 min`

> <font color='purple'>**What does a person do today, step by step?**</font>

### <font color='green'>Example: manual process to workflow</font>

> <font color='purple'>**Which part is the trigger and which parts are actions?**</font>

| Today (by hand) | Workflow node |
|:--|:--|
| A form arrives | Trigger: form submitted |
| Staff type it into a sheet | Action: add a row in Google Sheets |
| Staff decide the type | Action: AI node labels the enquiry |
| Staff write an email | Action: Gmail sends a reply |

> <font color='green'>**Result**</font> Three systems (form, sheet, email) joined by one trigger.

### <font color='green'>Extending it: what is out of scope</font>

> <font color='purple'>**Should the workflow also book the trial class?**</font>

> <font color="red">**🎯 Instructor Note**</font> Not yet. Plan only what the process needs today, then add.

> <font color='green'>**Result**</font> Start small; a short chain is easier to test.

### <font color='purple'>Quiz 1</font>

**Question:** What starts the chain?

**Options:**
- A) Staff opening the sheet
- B) A form being submitted
- C) The Gmail reply
- D) The AI label

**Correct Answer:** B

**Explanation:**
- **A)** Wrong: that is a manual action.
- **B)** Correct: it is the event that triggers the rest.
- **C)** Wrong: that is the last action.
- **D)** Wrong: it happens in the middle.

---

## <font color='blue'>Topic 2: Map Fields Between Services</font> `20 min`

> <font color='purple'>**How does the sheet know which answer goes in which column?**</font>

### <font color='green'>Example: the mapping table</font>

> <font color='purple'>**Which form answer fills which column?**</font>

| Form answer | Sheet column |
|:--|:--|
| Full name | name |
| Email address | email |
| What do you want to achieve? | goal |
| (set by the workflow) | type |

> <font color="red">**🎯 Instructor Note**</font> In n8n, drag the field from the left panel into the box. Check the preview.

> <font color='green'>**Result**</font> Each column gets one answer; the preview shows a real value.

> <font color='#b45309'>**Common mistake**</font> Mapping "Full name" into the email column because the order looked right.

### <font color='purple'>Quiz 2</font>

**Question:** The preview for the email column shows "Anita". What is wrong?

**Options:**
- A) The name was mapped into the email column
- B) The trigger did not run
- C) Gmail is offline
- D) Nothing is wrong

**Correct Answer:** A

**Explanation:**
- **A)** Correct: the wrong field is in the box.
- **B)** Wrong: the preview exists because data arrived.
- **C)** Wrong: Gmail is not used at this point.
- **D)** Wrong: an email column cannot hold a name.

---

## <font color='blue'>Topic 3: Branch on the AI Answer</font> `40 min`

> <font color='purple'>**How do corporate enquiries get a different path?**</font>

### <font color='green'>Example: the router</font>

> <font color='purple'>**What does the AI step return, and what does the router do with it?**</font>

```text
Read the enquiry. Reply with one word only:
Corporate if it is about a company or staff,
otherwise Individual.
```

| AI label | Path |
|:--|:--|
| Corporate | Email the sales lead |
| Individual | Email the trial slot to the person |

> <font color='green'>**Result**</font> One AI word decides the path.

### <font color='green'>Extending it: a filter for blank emails</font>

> <font color='purple'>**What should happen to Rohan, who left the email blank?**</font>

| Condition | Action |
|:--|:--|
| Email is not empty | Continue to the reply |
| Email is empty | Add a row to a "needs a call" tab |

> <font color="red">**🎯 Instructor Note**</font> Show both nodes: IF or Switch in n8n, Router with a filter in Make.

> <font color='green'>**Result**</font> Nothing fails silently; the blank row is kept for a person.

### <font color='purple'>Quiz 3</font>

**Question:** The AI returns "Corporate, probably". The router checks for exactly "Corporate". What happens?

**Options:**
- A) It goes to the sales lead
- B) It goes to the Individual path or none, because the text does not match
- C) The workflow is deleted
- D) The email is sent twice

**Correct Answer:** B

**Explanation:**
- **A)** Wrong: an exact match fails.
- **B)** Correct: extra words stop the match, so the prompt must demand one word.
- **C)** Wrong: nothing is deleted.
- **D)** Wrong: it does not repeat.

---

## <font color='blue'>Topic 4: Test Before Going Live</font> `25 min`

> <font color='purple'>**How do we know it works before a real person is emailed?**</font>

### <font color='green'>Example: sample data test</font>

> <font color='purple'>**What would you expect for each sample row?**</font>

| Sample | Expected result |
|:--|:--|
| Anita | Trial email sent |
| Rohan | Row in "needs a call" tab, no email |
| Zenix Tech | Email to sales lead |
| Meera | Trial email sent |

> <font color='green'>**Result**</font> Write expected results before you run, then compare.

### <font color='green'>Extending it: use test addresses</font>

> <font color='purple'>**Whose inbox should the test emails reach?**</font>

> <font color="red">**🎯 Instructor Note**</font> Use your own test address. Turn the workflow on only after all four rows match.

> <font color='green'>**Result**</font> Real people never get a test email.

### <font color='purple'>Quiz 4</font>

**Question:** Three of four sample rows match. What should you do?

**Options:**
- A) Turn it on; most match
- B) Fix the failing row and run all four again
- C) Delete the failing row
- D) Skip testing

**Correct Answer:** B

**Explanation:**
- **A)** Wrong: live data has the same gap.
- **B)** Correct: re-run to confirm the fix.
- **C)** Wrong: this hides the fault.
- **D)** Wrong: testing is the point.

---

## <font color='blue'>Closing: Outcome & Summary</font> `10 min`

> <font color='purple'>**1. What did we build? (Topic 1 and Topic 2)**</font>

A plan and a mapping from form to sheet.

> <font color='purple'>**2. How do we trust it? (Topic 3 and Topic 4)**</font>

A router for each path and a test on four sample rows.

### <font color='green'>Outcome</font>

| | By hand | Pipeline |
|:--|:-:|:-:|
| Time to reply | Up to 2 days | Minutes |
| Corporate enquiry | Same queue | Own path |
| Blank email | Silent failure | Saved for a call |

> <font color='green'>**Therefore,**</font> Plan small, map carefully, branch on one clear word, and test before live.

> <font color="red">**🎯 Instructor Note**</font> Reveal the opening poll: Rohan (blank email) and Zenix Tech (corporate) need other paths.

### <font color='green'>Summary</font>

| Learning objective | Takeaway |
|:--|:--|
| Design | Trigger, then actions, in order |
| Field mapping | One answer per column; check the preview |
| Branching | Router or filter on a clear value |
| Testing | Sample rows, expected results first |
| **Practical value** | You can automate a copy-and-email task and trust it |

---

# <font color='red'>Launch the Feedback Poll</font>

> <font color="red">**🎯 Instructor Note**</font> Reminder: launch the feedback poll now to collect learner feedback.
