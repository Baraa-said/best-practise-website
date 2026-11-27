# Companion skills

`best-practise-website` plans the site by itself. For the design and build steps it calls on
other skills by name, each loaded at the step it serves (see
`skills/best-practise-website/references/skill-stack.md`). None of them is required: when one
is not installed, the skill says so and carries on. The more of them you have, the better the
build.

They are other people's work. This table records where each one was installed from on the
machine this skill was built on, so you can find them. Check each repository's own licence
and read a skill before installing it.

## The core four

Install these first. They run in this order before any page code is written:
`frontend-design`, `find-skills`, `design-taste-frontend`, `impeccable`.

## Sources

| Repository | Skills |
|---|---|
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `security-and-hardening` |
| [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | `accessibility`, `seo` |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | `design-critique` |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design`, `webapp-testing` |
| [astrolicious/agent-skills](https://github.com/astrolicious/agent-skills) | `astro` |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | `threejs-react-three-fiber` |
| [cloudflare/skills](https://github.com/cloudflare/skills) | `web-perf` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `ai-seo`, `cro`, `seo-audit` |
| [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) | `playwright-best-practices` |
| [dammyjay93/interface-design](https://github.com/dammyjay93/interface-design) | `interface-design` |
| [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills) | `frontend-visual-qa` |
| [devmartinese/awwwards-animations-skill](https://github.com/devmartinese/awwwards-animations-skill) | `awwwards-animations` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `animate`, `animation-performance`, `review-animations` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `create-llms` |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `hyperframes`, `product-launch-video` |
| [hoodini/ai-agents-skills](https://github.com/hoodini/ai-agents-skills) | `mobile-responsiveness` |
| [iart-ai/web-animation-skills](https://github.com/iart-ai/web-animation-skills) | `glassmorphism`, `gsap-web` |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | `better-colors` |
| [juliobsz/skills](https://github.com/juliobsz/skills) | `awwwards` |
| [kylezantos/design-motion-principles](https://github.com/kylezantos/design-motion-principles) | `design-motion-principles` |
| [laravel/boost](https://github.com/laravel/boost) | `laravel-best-practices` |
| [leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill) | `design-taste-frontend`, `high-end-visual-design`, `minimalist-ui`, `redesign-existing-projects` |
| [lottiefiles/motion-design-skill](https://github.com/lottiefiles/motion-design-skill) | `motion-design` |
| [MengTo/Skills](https://github.com/MengTo/Skills) | `animation-systems`, `audit-ai-design-slop`, `build-awwwards-quality-sites`, `cinematic-gsap-lenis-motion-system`, `cinematic-scroll-storytelling`, `editorial-portfolio-chapters`, `masked-reveal`, `no-ai-design-slop`, `scroll-scrubbed-word-reveal` |
| [obra/superpowers](https://github.com/obra/superpowers) | `verification-before-completion` |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | `svg-character-animation` |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | `form-design`, `localization-design`, `navigation-patterns` |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `impeccable` |
| [resend/resend-skills](https://github.com/resend/resend-skills) | `resend` |
| [sanity-io/agent-toolkit](https://github.com/sanity-io/agent-toolkit) | `content-modeling-best-practices` |
| [skills-il/localization](https://github.com/skills-il/localization) | `hebrew-content-writer`, `hebrew-rtl-best-practices` |
| [spencerpauly/awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills) | `visual-qa-testing` |
| [stripe/ai](https://github.com/stripe/ai) | `stripe-best-practices` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-react-best-practices`, `vercel-react-view-transitions`, `web-design-guidelines` |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | `find-skills` |
| [wondelai/skills](https://github.com/wondelai/skills) | `refactoring-ui`, `top-design`, `ux-heuristics`, `web-typography` |
| [woocommerce/woocommerce](https://github.com/woocommerce/woocommerce) | `woocommerce-backend-dev` |
| [wordpress/agent-skills](https://github.com/wordpress/agent-skills) | `wordpress-router`, `wp-block-development`, `wp-block-themes`, `wp-interactivity-api`, `wp-patterns`, `wp-performance` |

Not recorded in the install log: `brag`, `threejs-fundamentals`, `ui-ux-pro-max`, and the other
`threejs-*` skills. Search for them with `find-skills`.

Most of these install with the skills CLI, for example:

```bash
npx skills add pbakaus/impeccable
```
