# 👋 Hi, I'm Ujwal Mojidra  

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6E40C9&center=true&vCenter=true&width=700&lines=MSc+Data+%26+Computational+Science+%40+UCD;Data+Scientist+%7C+ML+Engineer+%7C+AI+Builder;Agentic+AI+%7C+MLOps+%7C+Cloud+Technology;LangGraph+%7C+LangChain+%7C+RAG+%7C+LLMs;Building+systems+where+data+makes+decisions+%F0%9F%9A%80" alt="Typing SVG" />
  </a>
</p>

<p align="center">
<img src="koi/koi.gif" width="256" alt="My koi" />
</p>

name: Generate snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark&color_snake=#6E40C9

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<p align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=ujwal373&title=Profile%20Views" alt="Profile Views"/>
</p>

> I enjoy building systems where data makes decisions,
> models explain themselves, and code survives in production level.
  
✨ *Still learning. Still building. Occasionally refactoring life along with code.*
