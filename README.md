# 7 design repos my AI team installs

Skills are instructions your AI agent reads before it does a job. These seven are free, and each line under them is the install command from the repo's own page, read on 23 December 2026.

Read what a skill installs before you install it.

1. **[Emil Kowalski's skills](https://github.com/emilkowalski/skills)**. How an animation should feel, and when not to have one.

   ```text
   npx skills@latest add emilkowalski/skills
   ```

2. **[GSAP skills](https://github.com/greensock/gsap-skills)**. GreenSock's own guide to timelines and scroll animation.

   ```text
   npx skills add https://github.com/greensock/gsap-skills
   ```

3. **[three.js skills](https://github.com/CloudAI-X/threejs-skills)**. 3D, for the version of three.js that's out now.

   ```text
   npx skills add cloudai-x/threejs-skills
   ```

4. **[Anthropic's skills](https://github.com/anthropics/skills)**. We use two: `frontend-design` for pages and `canvas-design` for posters. In Claude Code:

   ```text
   /plugin marketplace add anthropics/skills
   /plugin install example-skills@anthropic-agent-skills
   ```

5. **[Diagram Design](https://github.com/cathrynlavery/diagram-design)**. Each diagram is one HTML file, in your own colours.

   ```text
   npx skills add cathrynlavery/diagram-design
   ```

6. **[unslop](https://github.com/heydamir/unslop)**. Finds what makes a page look AI-made, and redesigns it.

   ```text
   claude plugin install unslop --marketplace heydamir/unslop
   ```

7. **[Marketing skills](https://github.com/coreyhaines31/marketingskills)**. The words on the page: headlines, search and launch copy.

   ```text
   npx skills add coreyhaines31/marketingskills
   ```
