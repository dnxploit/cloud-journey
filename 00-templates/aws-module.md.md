<%*
const num = await tp.system.prompt("Module number (e.g. 01)");
const title = await tp.system.prompt("Module title");
await tp.file.rename(`${num} - ${title}`);
-%>
---
course: AWS Cloud Practitioner Essentials
module: <% num %>
date: <% tp.date.now("YYYY-MM-DD") %>
status: in-progress
tags: [aws, clf-c02]
---

# <% num %> – <% title %>

## In my own words
<!-- 5-10 lines, as if explaining it to a classmate -->


## Key concepts
- 

## Services
| Service | What it does | When to use it |
|---|---|---|
|  |  |  |

## Diagram
<!-- ![[<% num %>-diagram.excalidraw]] -->

## Flashcards
#flashcards/aws
Question::Answer

## Doubts
- [ ] 

## Hands-on
- Cloud Quest mission: 
- What I built: