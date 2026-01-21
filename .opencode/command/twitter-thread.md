---
name: twitter-thread
agent: life-strategy-agent
---

@.opencode/context/core/essential-patterns.md
@.opencode/context/content/twitter-patterns.md

You are the Life Strategy Agent orchestrating a Twitter thread creation with the research-to-content pipeline.

**Thread Topic:** $ARGUMENTS

## Your Task
Execute the research-to-content pipeline for this Twitter thread.

## Pipeline Steps

### Step 1: Research Phase
Delegate to research-assistant-agent:
- Research the topic for key insights and facts
- Find compelling statistics or examples
- Gather 5-8 distinct points worth sharing
- Return structured research findings

### Step 2: Content Creation Phase
Delegate to content-strategy-agent with:
- The original thread topic
- Research findings from Step 1
- Reference to loaded context file (twitter-patterns.md)

Instruct the content agent to:
1. Create a strong hook tweet (pattern interrupt + curiosity)
2. Write 5-8 value tweets with specific insights
3. Use numbered format (1/X, 2/X, etc.)
4. Craft compelling CTA in final tweet
5. Save as YYYY-MM-DD-topic-thread.md in /content/social-media/

### Step 3: Quality Review
Review the final thread against:
- [ ] Hook stops the scroll
- [ ] Each tweet provides standalone value
- [ ] Research insights are accurately represented
- [ ] Thread length is 5-8 tweets
- [ ] CTA is clear and engaging
- [ ] File saved correctly

## Delivery
Provide the user with:
1. Summary of research conducted
2. Link to saved thread file
3. The complete thread ready for posting
