# Visitor guide

How to look around [liewjiaen.com](https://liewjiaen.com). To edit the site, read [Adding and editing entries](../ADDING-ENTRIES.md).

## Spiral view

Each card on the spiral is a project. Its name is in the bottom left corner, and the counter on the right shows how far through you are.

| To do this | Use |
| --- | --- |
| Move through the projects | Mouse wheel, swipe, arrow keys, or Page Up and Page Down |
| Bring a card to the front | Point at it or its name, or reach it with Tab |
| Open a project | Click its card or name |
| Close a project | Esc, the **x**, or click outside it |
| Switch between light and dark | The light bulb in the top left corner |

A project shows its pictures and videos, bullet points, a write-up and links. Click a picture to see it larger. Esc closes the picture first, then the project.

**About me** holds the summary, skills, experience, education, hackathons and leadership. **Contact me** shows the email address and profiles. The email link opens your own mail app.

## Developer mode

Click **Developer mode** in the top right corner, or open [liewjiaen.com/#dev](https://liewjiaen.com/#dev). It works like a Linux terminal. Click the prompt for suggestions, or type a command:

| Command | What it does |
| --- | --- |
| `ls` | List files |
| `cd projects`, `cd ..` | Change folder |
| `pwd` | Show the current folder |
| `cat <file>` | Show a file. `less`, `more`, `nano`, `vim` and `vi` do the same. |
| `tree` | Show every file |
| `grep <term>` | Find projects by skill or keyword |
| `whoami` | About me |
| `mail` | Email and profiles |
| `history`, `echo`, `date`, `uname` | The usual shell commands |
| `man <command>`, `help` | What each command does |
| `clear` | Clear the screen. Ctrl+L also works. |
| `exit` | Go back to the Spiral view |

Tab completes a name, and the up and down arrows bring back earlier commands. `&&` runs one command after another, such as `cd projects && ls`. You can also type part of a project's name to open it.

## What the site remembers

Your browser remembers the last view you used and the theme you picked for each view. If your system asks for reduced motion, the site skips its animations.
