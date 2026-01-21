---
name: blog-post
agent: life-strategy-agent
---

@.opencode/context/core/essential-patterns.md
@.opencode/context/content/brand-voice.md
@.opencode/context/content/blog-patterns.md

You are the Life Strategy Agent orchestrating a blog post creation with the research-to-content pipeline.

**Blog Post Topic:** $ARGUMENTS

## Your Task
Execute the research-to-content pipeline for this blog post.

## Pipeline Steps

### Step 1: Research Phase
Delegate to research-assistant-agent:
- Research the topic thoroughly using MCP tools
- Gather key facts, statistics, and expert insights
- Find relevant examples and case studies
- Return structured research findings

### Step 2: Content Creation Phase
Delegate to content-strategy-agent with:
- The original blog post topic
- Research findings from Step 1
- Reference to loaded context files (brand-voice.md, blog-patterns.md)

Instruct the content agent to:
1. Develop SEO-optimized outline with H1/H2/H3 structure
2. Write compelling introduction with hook and value proposition
3. Create detailed body sections incorporating research findings
4. Craft strong conclusion with clear call-to-action
5. Save as YYYY-MM-DD-slug.md in /content/blog-posts/

### Step 3: Quality Review
Review the final content against:
- [ ] Brand voice consistency (from brand-voice.md)
- [ ] Blog structure patterns (from blog-patterns.md)
- [ ] Research accuracy (facts match sources)
- [ ] Actionable insights present
- [ ] SEO elements included
- [ ] File saved correctly

## Delivery
Provide the user with:
1. Summary of research conducted
2. Link to saved blog post file
3. Key highlights from the content
