# OnTrack

OnTrack helps a start-up that is growing from 5 to 25 people give its Gen Z team clear roles, goals and feedback, so people stay motivated through the change. Built for the Topic 10 Hackathon, challenge E3: From 5 to 25, outgrowing the founders.

**Live app:** https://charming-strudel-6bb105.netlify.app/

## How it works

The menu has four groups: Home (a personal dashboard with to-dos, deadlines and a calendar), Work (Race, Lanes, Sprint), People (Team, Growth, Pulse, Journey) and Brain (Ask the Brain chat, Knowledge, Connect your AI). Brand settings let a company upload its brand book (PDF or image) and the app takes on its colours. The whole team runs one race toward each project's objective. Every task is a lane with one runner who owns it and one coach who approves it. Points go to the team and come from approved work, first-try quality, learning and helping a teammate, never from speed.

## Course models inside the app

| Model | Where the user sees it |
|---|---|
| OKRs | Work, Race: the objective is the finish line and key results are checkpoints. A key result without a number shows "Can't place this checkpoint". |
| Fayol: division of work, unity of command | New lane form: one runner and exactly one coach. Picking two coaches shows a warning and blocks saving. |
| Clear expectations | A lane stays locked until its "Done means" card is written. The runner ticks it as a quality self-check before review. |
| Situational leadership | People, Team: open a person to see skill and confidence and the matching Directing, Coaching, Supporting or Delegating style. Only the person and their coach see it. |
| Psychological safety | Cramp button sends a private "I'm stuck" to the coach. "Needs changes" never removes points. |
| Hawthorne effect | People, Pulse: anonymous weekly check-in and team results. |
| Kotter: short-term wins | Work, Sprint: team score, quick wins, thank-yous and the Finish sprint podium. |
| Lewin and ADKAR | People, Journey: where the company is in its change. |
| ADKAR (knowledge, ability) and psychological safety | Brain (Ask, Knowledge, Connect your AI): the company's internal database. Ask the Brain, playbooks, lessons and honest mistakes (sharing earns points), draft-to-final examples, who knows what, private coaching tips, the automation path and open questions. The Brain is a coach, not a judge. |

Use **Theory lens** (sidebar, or your avatar on a phone) to show or hide the theory labels, and switch person to see the app as the founder, a team lead or a new hire.

## Tech

One self-contained `index.html` file: HTML, CSS and plain JavaScript with the Poppins font. Colours come from the OnTrack brand board in Canva. The demo data is fictional and is stored only in the visitor's browser. The repository contains no keys or passwords.
