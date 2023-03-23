# Creating Contents

Creating content for the CTF Team website is an important way to keep the site up-to-date and engaging for our users.

This website use [Jekyll](https://jekyllrb.com), a static site generator that allows to build websites from plain text files, without the need for a database or server-side scripting.

## Collections

In Jekyll, collections are used to group similar content together. For the CTF Team website, we use several different collections to organize our content:

- `hackers`: contains profiles of the V:HackaBoia CTF Team members.
- `ctfs`: contains information about the CTFs that the V:HackaBoia CTF Team has participated in.
- `writeups`: contains writeups for the CTF challenges that the V:HackaBoia CTF Team has completed.
- `events`: contains information about upcoming events related to cybersecurity or other relevant topics, such as workshops, conferences, or hackathons.
- `posts`: contains blog posts about a range of topics related to cybersecurity and CTFs, including tools, techniques, news, and other relevant subjects.

### _hackers

The `hackers` collection contains profiles of individual members who are part of the CTF Team. These profiles can include information such as the member's nickname, name, skills, interests, and contributions to the team.

To create a new profile for a hacker, follow these steps:

1. Create a new file in the `_hackers` directory. The filename should be in the format `hackername.md`, where hackername is the nickname of the member (with spaces replaced by hyphens).

2. Add front matter to the top of the file to specify the metadata for the profile:

- `layout`: use `hacker` layout for profile rendering with all related writeups without adding them manually in this file
- `name`: member nickname
- `real_name`: member real name (optional, not implemented)
- `role`: organizational role in CTF team, used for ordering list of members of team
- `skills`: list of your personal skills and favorite CTF's category
- `avatar`: filename of your avatar uploaded in `_hackers/avatar` folder (optional)
- `github`: GitHub username (optional, not implemented)

Actually there are some available skills: `[pwn, web, network, crypto, forensics, code, reversing, android, stego, osint, hardware]`.

If you need other skills create a new issue in GitHub Repository.

For example, add this at top of the file:

```yaml
---
layout: hacker
name: Newbie
real_name: ""
role: 'Member'
skills: ['code', 'osint']
avatar: "avatar.jpeg"
github: ""
twitter: ""
---
```

In addition to the name, skills, role, avatar, and other fields shown above, you can include any other metadata you'd like to include in the profile.

3. Add content to the file to describe your background, experiences, and contributions to the team. You can use Markdown syntax to format the content.

```md
# Whoami

I'm a 25 year old student interested in cybersecurity stuff...
```

4. Upload your avatar (if you have one) in `_hackers/avatar` folder with same filename of `avatar` metadata.

5. Save the file and commit it.

Once you've created a new profile for a hacker, it will be automatically included in the hackers collection and can be accessed programmatically in your Jekyll templates, your profile (with all writeups related) will be available in some minutes on website.

### _ctfs

The ctfs collection contains information about CTF competitions that the University CTF Team participates in. Each document in the collection represents a single CTF competition and includes metadata such as the CTF's name, type, start and end dates, URL, and more.

To create a new document for a CTF competition, follow these steps:

1. Create a new file in the `_ctfs` directory of your Jekyll site. The filename should be in the format ctfname-YYYY.md, ctfname is the name of the CTF competition (with spaces replaced by hyphens) and YYYY is the year the CTF took place.

2. Add front matter to the top of the file to specify the metadata for the CTF competition:

- `layout`: use `ctf` layout for ctf rendering with related writeups
- `name`: ctf name is should be the same of markdown filename
- `type`: type of CTF (e.g. `Jeopardy`, `A/D`)
- `description`: short description about event and organizer
- `image`: filename image of event uploaded in `_ctfs/logos` folder (optional)
- `start_date`: date and time for event start in UTC +1 timezone
- `end_date `: date and time for event start in UTC +1 timezone
- `url`: link for access to CTF event
- `ctftime`: link of event on CTFTime platform (optional, not implemented)
- `rank`: final rank of team in competition (optional if it is a future event)
- `teams`: number of team participating in competition (optional if it is a future event)
- `max_score`: maximum score for flag (Jeopardy) or 1st team points (A/D) (optional)
- `weight`: reflects level of difficulty or importance of the competition (optional, use CTFTime weight)

For example, add this at top of the file:

```yaml
---
layout: ctf
name: "b01lers 2023"
type: "Jeopardy"
description: "University of Purdue's CTF team CTF."
image: b01lers.svg
start_date: "2023-03-17 22:00:00"
end_date: "2023-03-19 22:00:00"
url: "https://ctf.b01lers.com/"
ctftime: "https://ctftime.org/event/1875"
rank: 31
teams: 872
max_score: 500
weight: 36.84
---
```

In addition to the layout, name, start_date, end_date, and other fields shown above, you can include any other metadata you'd like to include useful for CTF description.

3. Add content to the file to describe in more detail, for example describing CTF Experience, including a review of tasks or organizational stuff. You can use Markdown syntax to format the content.

4. Upload event image (if available) in `_ctfs/logos` folder with same filename of `image` metadata.

5. Save the file and commit it.

### _writeups

The `writeups` collection contains writeups of challenges that the V:HackaBoia CTF Team has solved in various competitions.

These writeups provide a detailed explanation of the solution to a particular challenge, including the steps taken to solve it, the tools and techniques used, and any other relevant information.

To create a new writeup for a challenge, follow these steps:

1. Create a folder for writeup's ctf (`_writeups/ctf/`), if not exists.

2. Create a new file in the `_writeups/ctf/` directory of your Jekyll site. The filename should be in the format `challengename.md`, where `challengename` is the name of the challenge (with spaces replaced by hyphens).

3. Add front matter to the top of the file to specify the metadata for the CTF competition:

- `layout`: use `default` layout, there is not yet a custom a layout for writeups
- `ctf`: name of linked `ctfs` collection
- `name`: name of task
- `description`: short description of task (optional, not implemented)
- `category`: category of task (e.g. Misc, Reversing, Pwnable, etc...)
- `points`: points of task (Jeopardy) or ATK/DEF ratio points (A/D)
- `solves`: # of solves during CTF event
- `tags`: list of tag (tools, techniques, other stuff...)
- `author`: list of authors of solutions (linked to `hackers` collection)
- `date`: date of writeup (used for ordering writeups list)

For example, add this at top of the file:

```yaml
---
layout: default
ctf: "b01lers 2023"
name: "abhs"
description: "Just a warmup."
category: "Misc"
points: 79
solves: 92
tags: ["shell"]
author: ["quby"]
date: 2023-03-18
---
```

In addition to the layout, ctf, name, category, and other fields shown above, you can include any other metadata you'd like to include useful for writeup description.

4. Add content to the file to describe the challenge and solution for the challenge. You can use Markdown syntax to format the content.

For example, add those lines:

```md

# abhs (79 pts, 92 solved) 

Just a warmup.

`nc abhs.bctf23-codelab.kctf.cloud 1337`

Author: dm

## Solution

...
```

5. Save the file and commit it.

Once you've created a new writeup for a challenge, it will be automatically included in the writeups collection and can be accessed programmatically in your Jekyll templates, linked CTF and Hackers page will be updated adding a link to new writeup.

### _events

The `events` collection contains information about upcoming events related to cybersecurity or other relevant topics, such as workshops, conferences, or hackathons.

Unlike the other collections, there is no specific Jekyll layout for rendering documents in the Events collection. Instead, you can create a simple Markdown file with the necessary information and include it in the collection directory.

### _posts

The `posts`collections contains blog posts about a range of topics related to cybersecurity and CTFs, including tools, techniques, news, and other relevant subjects.

Unlike the other collections, there is no specific Jekyll layout for rendering documents in the Posts collection. Instead, you can create a simple Markdown file with the necessary information and include it in the collection directory.
