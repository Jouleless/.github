# Jouleless Organization Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish an accurate, concise GitHub organization profile for Jouleless.

**Architecture:** Add one GitHub-Flavored Markdown file at the path GitHub reserves for public organization profiles. The README communicates the verified problem, approach, outcomes, and authoritative external links; it intentionally contains no unsupported claims or repository-specific guidance.

**Tech Stack:** GitHub-Flavored Markdown; GitHub organization profile convention.

---

### Task 1: Publish the public organization profile

**Files:**
- Create: `profile/README.md`
- Verify: `profile/README.md`

- [ ] **Step 1: Create the organization profile README**

```markdown
# Jouleless

## Batteryless IoT for a more sustainable, scalable connected world.

Jouleless builds energy-harvesting sensors that help IoT deployments operate without batteries or wired power.

## The challenge

Large-scale IoT relies on power and communication autonomy. Battery replacement and wiring add maintenance, downtime, and deployment constraints.

## Our approach

Our sensors harvest ambient energy from **light, heat, and vibration**. This removes the need for batteries or wired connections and supports continuous, reliable, maintenance-free operation.

## Why it matters

- Reduce operational downtime and maintenance burden.
- Avoid battery waste and reduce the carbon impact of IoT deployments.
- Enable larger, more sustainable connected systems.

## Learn more

- [Website](https://jouleless.com/)
- [Our vision](https://jouleless.com/about/vision)
- [Our solution](https://jouleless.com/about/solution)
- [LinkedIn](https://www.linkedin.com/company/jouleless1/)
```

- [ ] **Step 2: Validate the intended public-profile path and content**

Run: `python3 -c "from pathlib import Path; text = Path('profile/README.md').read_text(); assert all(url in text for url in ('https://jouleless.com/about/vision', 'https://jouleless.com/about/solution', 'https://www.linkedin.com/company/jouleless1/'))"`

Expected: exit status `0`; `profile/README.md` exists and contains all authoritative links.

- [ ] **Step 3: Inspect the rendered Markdown on GitHub**

Open `https://github.com/Jouleless/.github/blob/main/profile/README.md` and confirm that headings, three bullets, and four links render without broken Markdown.

- [ ] **Step 4: Commit the public profile**

```bash
git add profile/README.md
git commit -m "docs: add organization profile"
```
