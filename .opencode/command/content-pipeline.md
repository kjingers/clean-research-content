---
name: content-pipeline
agent: life-strategy-agent
---

@.opencode/context/core/essential-patterns.md
@.opencode/context/content/brand-voice.md
@.opencode/context/content/blog-patterns.md
@.opencode/context/content/twitter-patterns.md

You are the Life Strategy Agent executing a full research-to-content pipeline.

**Topic:** $ARGUMENTS

## Your Task
Execute the complete research-to-content pipeline, producing BOTH research documentation AND content pieces.

## Pipeline Overview
```
Research Phase → Save Research → Content Phase → Save Content → Deliver Both
```

## Step 1: Comprehensive Research
Delegate to research-assistant-agent:
- Conduct thorough research on the topic
- Use all available MCP tools (context7, gh_grep, microsoft-learn, fetch)
- Gather minimum 5 credible sources
- Focus on actionable insights and specific examples
- Return structured research in full format

**Save research to:** `/research/YYYY-MM-DD-topic-slug.md`

## Step 2: Blog Post Creation
Delegate to content-strategy-agent:
- Provide the research findings from Step 1
- Reference brand-voice.md and blog-patterns.md
- Create comprehensive blog post (1000-1500 words)
- Include SEO elements and strong CTA

**Save blog post to:** `/content/blog-posts/YYYY-MM-DD-slug.md`

## Step 3: Twitter Thread Creation
Delegate to content-strategy-agent:
- Provide the research findings from Step 1
- Reference twitter-patterns.md
- Create engaging thread (5-8 tweets)
- Strong hook and CTA

**Save thread to:** `/content/social-media/YYYY-MM-DD-topic-thread.md`

## Step 4: Quality Review

### Research Quality
- [ ] Minimum 5 credible sources
- [ ] Actionable insights present
- [ ] All claims cited

### Blog Post Quality
- [ ] Brand voice consistent
- [ ] SEO structure correct
- [ ] 1000-1500 words
- [ ] Strong hook and CTA

### Twitter Thread Quality
- [ ] Hook stops scroll
- [ ] 5-8 valuable tweets
- [ ] Clear CTA

## Final Delivery
Provide the user with a summary including:

1. **Research Summary**
   - Key findings overview
   - File location: `/research/...`

2. **Blog Post Summary**
   - Title and key sections
   - File location: `/content/blog-posts/...`

3. **Twitter Thread Summary**
   - Hook tweet preview
   - File location: `/content/social-media/...`

4. **Next Steps**
   - Suggested edits or improvements
   - Publishing recommendations
