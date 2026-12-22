---
name: start-project
description: Set up a new project made from the Madav project template. Use when CLAUDE.md still says "Not set up yet", or when the owner says "start project". Nothing is built.
---

# Start a project

This fills in the project's own files. Nothing is built.

If this repository is the template itself (`madav-project-template`), stop and say so. The template stays blank.

1. Ask the owner, one selectable prompt at a time, the recommended option first, each option with what speaks for it and against it:
   - what the product is and who it is for (the owner's words go into `docs/product.md`);
   - how many workers may run at once;
   - where the owner will look at a build (the one link), if there is one yet.
2. Look at the repository and work out the commands: the targeted checks for one change, the full walk, the build, how to publish.
   A command that does not exist yet stays "(not set)". Never invent one.
3. Fill in `CLAUDE.md`: the project's name, "This project's settings", "Commands" and "Where things are". Remove the "Not set up yet" note.
   Leave its first line, `@AGENTS.md`, as it is. Never edit `AGENTS.md`.
4. Write the status file: who coordinates, and that nothing is merged or running yet.
5. Show the owner what was written, then propose next steps as a selectable prompt.
