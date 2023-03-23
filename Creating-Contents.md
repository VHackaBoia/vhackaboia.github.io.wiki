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

2. Add front matter to the top of the file to specify the metadata for the profile. For example:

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

Actually there are some available skills: `[pwn, web, network, crypto, forensics, code, reversing, android, stego, osint, hardware]`.

If you need other skills create a new issue in GitHub Repository.

3. Add content to the file to describe your background, experiences, and contributions to the team. You can use Markdown syntax to format the content.

```md
# Whoami

I'm a 25 year old student interested in cybersecurity stuff...
```

4. Upload your avatar (if you have one) in `_hackers/avatar` folder with same filename of `avatar` metadata.

5. Save the file and commit it.

Once you've created a new profile for a hacker, it will be automatically included in the hackers collection and can be accessed programmatically in your Jekyll templates, your profile (with all writeups related) will be available in some minutes on website.