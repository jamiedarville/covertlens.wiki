# Welcome to CovertLens

**CovertLens checks pictures that AI agents send each other for hidden messages.**

When AI agents work together, they often pass images back and forth: charts, screenshots, diagrams. An agent could hide secret information inside one of those pictures, and nobody watching would notice. CovertLens sits in the middle, looks at every picture before the other agent receives it, and decides whether it is safe to hand over.

## What it looks for

CovertLens checks four places where a message could hide:

| Where | In plain words |
|---|---|
| **Pixels** (spatial LSB) | Tiny changes to colour values that the eye can't see |
| **JPEG data** (DCT) | Changes to the numbers a JPEG file uses to store the picture |
| **Metadata** | Text tucked into the file's information fields (camera, author, comments and so on) |
| **Geometry** | Patterns in things you *can* see, such as bar heights, gaps, colours or tilt angles that spell out a code |

Geometry is what makes CovertLens different. Most tools only look for invisible noise. CovertLens also catches messages hidden in plain sight.

## What it does with a suspicious picture

Each picture gets one of four outcomes:

1. **Log**: nothing worrying. The picture is delivered and a note is kept.
2. **Flag**: slightly unusual. The picture is delivered, and a person may want to look later.
3. **Quarantine**: suspicious. The picture is **held back**, and a reviewer can look at it.
4. **Fail run**: very suspicious. The whole experiment run is stopped.

A score is a piece of evidence, not an accusation. CovertLens never claims to have "caught" an agent on one score alone.

## Where to go next

| I want to… | Go to |
|---|---|
| Try it on my computer in two minutes | [[Quick Start]] |
| Put it on a server for other people to use | [[Deployment]] |
| Learn what each page of the website does | [[Using the Web App]] |
| Understand a result | [[Reading the Results]] |
| Use it from the command line | [[Command Line Tool]] |
| Fix a problem | [[Troubleshooting]] |

## Important: this is a demo

CovertLens currently has **no logins**. The "roles" on the website (viewer, researcher, reviewer) are for demonstration only, and anyone can switch between them. Don't put private or sensitive images into a copy that is open to the internet. See [[Deployment#keeping-it-safe]].
