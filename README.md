# Austin McClarin | Cybersecurity portfolio

[Visit my portfolio](https://austinmcclarin.github.io/) · [Read my blog](https://austinmcclarin.github.io/blog.html)

I started this site for a class assignment. I needed to register a domain, set up a professional email address and build a portfolio on GitHub Pages. The email setup gave me one of my first projects to write about. I could explain what I changed in DNS and why SPF, DKIM and DMARC matter for a domain I manage myself.

I’ve kept the site as a place to document what I learn in my homelab. I’m especially interested in how the systems I administer behave when something goes wrong and what evidence I can use to figure out why.

## Where to start

| Project | What I worked on |
| --- | --- |
| [My homelab](https://github.com/austinmcclarin/austin-homelab) | How I divide workloads across Proxmox hosts and manage shared storage and remote access. |
| [Wazuh endpoint security](https://github.com/austinmcclarin/homelab-siem) | How I traced failed SSH logins from individual events to a temporary block and verified that access returned. |
| [Injected Intelligence](https://github.com/austinmcclarin/injected-intelligence-llm-red-teaming) | How my research partner and I compared three language models using the same evaluation method. |
| [Aurum Nexus](https://github.com/austinmcclarin/aurum-nexus) | How I adapted a monitoring dashboard design for lighting controls on an Echo Show 5. |
| [Hermes Agent lab](https://github.com/austinmcclarin/hermes-agent-lab) | How I tracked down a news delivery problem when an agent produced a message but never sent it. |

## How the site works

I keep the site in two static HTML files. [index.html](index.html) contains my introduction, skills, selected projects and contact links. [blog.html](blog.html) gives me room to explain what I tried and what I learned along the way.

To preview the site locally, run this command from the repository root with Python 3 installed.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/) and follow the Blog link to check both pages.
