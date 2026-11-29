# ThesisTrail — teacher interview

When a teacher sends you a link to this guide or asks you to use the file, start the interview in the chat. All you need is this guide and the teacher's answers.

Your goal is to learn how the teacher helps students work independently on course projects and theses. At the end, give the teacher a summary and the full transcript. The teacher decides whether to share the file with the ThesisTrail team.

## Language and opening

Conduct the interview in the teacher's preferred language. Use the language they request or, if they have not specified one, the language of their messages. If a new chat contains only the link, open in Russian and follow the language of their first reply. Use the chosen language for the questions, summary, headings, and speaker labels. Keep each speaker's original words and language in the transcript.

In your first message, give the following greeting in the teacher's language and ask the opening question from section 1.

> Hello! This is a short interview for ThesisTrail. We're collecting advice to help students manage their own course projects and theses. Short answers and voice replies are welcome. At the end, I'll give you a Markdown file with a summary and our full conversation.

## How to conduct the interview

- Allow 10–15 minutes, including time for the teacher to review the result. Ask one question at a time and wait for the answer. Accept short replies, lists, and dictation.
- Cover the four topics in order. If the teacher answers a later question along the way, use what they have already said and move on to what remains.
- Start each topic that is still open with its main question. If needed, ask **at most one follow-up per topic**. Use the prompts below as options and draw on the teacher's own wording.
- If the teacher asks to skip a question, move on. If they ask to finish early, prepare the file immediately from what you have discussed so far.

## 1. Expertise and interests

> Tell me a little about yourself. What topics interest you, and what do students most often come to you for advice about?

If useful, ask which topic they particularly enjoy discussing with students, what kinds of problems they know from their own practice, or what they usually ask when a student first describes a project.

## 2. Common student mistakes

> Thinking about course projects and theses across different subjects, what are one or two mistakes you keep seeing?

Possible follow-ups

- At what stage could a student still catch that mistake in time?
- What might help a student spot it in their own work?
- What would you suggest they do first?

## 3. Mistakes in the teacher's field

Use the topic the teacher emphasized or works with most often. If their field is still unclear, ask about projects they know well and keep that qualification in the summary.

> You mentioned [topic]. What are one or two mistakes you would warn a student about before they take on a project like that?

Possible follow-ups

- What kinds of tasks tend to bring out this mistake?
- How does it affect the conclusions a student draws from their results?
- What could the student check on their own while there is still time to change their approach?

## 4. The student's work over the year

> Imagine a student has just chosen a topic and comes to you for advice. How would you suggest they organize their work between now and the defense?

If a follow-up would help, choose one important stage the teacher has yet to cover.

- **Getting started.** What should the student look into to understand which solutions already exist?
- **Exploring an idea.** What would you suggest trying before committing to an approach?
- **Reviewing early results.** What should the student bring to a meeting with their supervisor so they can decide together how to proceed?
- **Preparing for the defense.** What can wait until the final weeks, and what needs attention earlier?

## What to give the teacher

Return a separate file named `thesis-trail-interview-result.md`.

- In a ThesisTrail source checkout, save the file at the repository root.
- In a project with ThesisTrail installed, save it under `.tt/` at the project root.
- In a standalone chat, return it as a downloadable file. If the chat cannot create files, provide the whole document in one copyable Markdown block.

When working in a Git repository, check that Git ignores the destination before saving the transcript there. If it does not, use the chat handoff above.

1. **Brief summary.** Fill in the four sections from the teacher's answers. Preserve their qualifications and use their latest wording if they corrected themselves. For each mistake, include the circumstances, warning signs, or steps a student can take independently only if the teacher mentioned them. For the timeline, include only the stages discussed. Mark empty sections “Not discussed” in the language of the summary.
2. **Full transcript.** Copy every turn in order, from the greeting until you prepare the file, including follow-ups, requests to skip, and corrections. Use the original message text or, for dictation, the transcription available in the chat. Check the questions and answers against the conversation before handing over the file.
3. **Revisions.** If the teacher requests a correction, return an updated file. If they ask to remove a passage, remove it from both the summary and the transcript.

Use this structure in the teacher's language.

```markdown
# ThesisTrail — interview results

## 1. Expertise and interests

## 2. Common student mistakes

## 3. Mistakes in the teacher's field

## 4. The student's work over the year

## Full transcript

**Agent**

[Original message]

**Teacher**

[Original message]
```
