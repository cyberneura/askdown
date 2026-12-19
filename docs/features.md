# What askdown can do

askdown asks a person questions in a desktop window. An AI agent writes the questions into a Markdown file and runs
`askdown` on it; the person answers in the window, and the agent gets the answers back as JSON. This page shows what
you can ask with it.

![Choosing a header picture, then clicking where a button should go on a page](images/demo.gif)

- [Write the questions in Markdown, get the answers as JSON](#write-the-questions-in-markdown-get-the-answers-as-json)
- [Choose from pictures or videos](#choose-from-pictures-or-videos)
- [Click a point on a picture or a video frame](#click-a-point-on-a-picture-or-a-video-frame)
- [Draw on a picture or a blank sheet](#draw-on-a-picture-or-a-blank-sheet)
- [Mark a part of an audio or video file](#mark-a-part-of-an-audio-or-video-file)
- [Pick a colour](#pick-a-colour)
- [Ask again, starting from the last answers](#ask-again-starting-from-the-last-answers)
- [Use it from any agent or script](#use-it-from-any-agent-or-script)

## Write the questions in Markdown, get the answers as JSON

![A window showing a short explanation, a command in a code block, and two choice questions with answers selected](images/markdown-questions.png)

A question is a code block marked `askdown`, written in YAML. The rest of the file is shown as normal Markdown
around the questions: headings, links, pictures, videos and code blocks (with a copy button). So the agent can
explain the situation and show what it is about to do, right above the question.

````markdown
The command I will run:

```sh
./scripts/deploy.sh --env "$TARGET" --flags "$FLAGS"
```

```askdown
id: target
type: choice
question: Where should I deploy it?
required: true
options:
  - staging
  - { label: Production, value: production, description: Customers see it at once }
```
````

Choices can allow more than one answer and add a free-text "other" field. When the person presses **Submit**, the
answers are printed as JSON and the command ends:

```json
{
  "target": { "selected": ["staging"] },
  "flags": { "selected": ["free-shipping-banner", "gift-wrapping"] }
}
```

The answers are also written into the file, under each question, so the file becomes a record of what was decided.

## Choose from pictures or videos

![Three header pictures and a video clip to choose from, with Forest selected](images/picture-choice.png)

The options of a `media-choice` question are pictures or video clips, each with a label and an optional note. Use it
when the person has to see the options to choose: designs, thumbnails, generated images.

```askdown
type: media-choice
options:
  - { label: Sunrise, value: sunrise, src: media/header-sunrise.png }
  - { label: Ocean, value: ocean, src: media/header-ocean.png }
```

## Click a point on a picture or a video frame

![A shop page with a marker where the person clicked](images/point.png)

A `point` question shows a picture and the person clicks on it. The answer has the position in pixels and as a
fraction of the size, so "put the button here" needs no explaining in words. With `multiple: true` the person can
mark several points. On a video, the person moves to a frame first, and the answer also has the time in seconds.

```json
{ "buy-button": { "width": 720, "height": 450, "points": [{ "x": 590, "y": 311, "rx": 0.8194, "ry": 0.6907 }] } }
```

## Draw on a picture or a blank sheet

![A red circle drawn around the stretched "Spring Sale" text on a shop page](images/draw.png)

A `draw` question gives the person a pen, on top of a picture or on a blank sheet. They can circle the part that is
wrong, or sketch the layout they have in mind. The pen colour and width can be changed, and Undo and Clear are
there. The drawing is saved as a PNG file next to the Markdown file, and the answer gives its path.

## Mark a part of an audio or video file

![An audio player with the part from 2 to 4.5 seconds highlighted, start and end fields, and a video question below](images/range.png)

A `range` question plays an audio or video file and asks for a part of it: where the chorus starts and ends, which
seconds of a clip to keep. The person can set the start and end from the current play position, move them by 0.1 or
0.5 seconds, and play just that part to check. The answer is the start and end in seconds.

## Pick a colour

![A colour field with #e0245e and a text question for the button label](images/color.png)

A `color` question has a colour picker and a field for the `#rrggbb` value. The answer is the value, ready to put in
a stylesheet.

## Ask again, starting from the last answers

Run `askdown` again on the same file and the window starts with the answers already in the file. The person changes
only what needs changing. A drawing from last time is shown as the background, and stays the answer if nothing new
is drawn. With `--no-write`, the file is not changed and the answers go to standard output only.

## Use it from any agent or script

askdown waits until the person answers, so it works as the "ask the user" tool for agents that do not have one,
such as Codex. The exit code tells what happened, so a script can act on it:

| Exit code | Meaning |
| --- | --- |
| 0 | Answered. JSON on standard output. |
| 1 | Error, for example a question that cannot be read. No window opens. |
| 2 | The window was closed without submitting. |
| 3 | Timed out (`--timeout`). |

`askdown --list file.md` checks the questions without opening a window. The repository has a skill that teaches
AI agents (Claude Code, Codex, Cursor and others) when to use askdown and how to write the questions; see
[For agents: the skill](../README.md#for-agents-the-skill).
