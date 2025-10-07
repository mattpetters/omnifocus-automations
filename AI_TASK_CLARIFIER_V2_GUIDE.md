# AI Task Clarifier v2 - Complete Guide

## Overview

AI Task Clarifier v2 is an **interactive** task enhancement tool that asks you clarifying questions, then uses your answers to intelligently improve your task. It combines analysis, conversation, and automation to help you think through gaps in your planning.

## How It Works

### 5-Phase Workflow

**Phase 1: Analysis**
- AI analyzes your task
- Identifies gaps and ambiguities
- Generates 2-5 clarifying questions

**Phase 2: Questions**
- Shows you the questions in a form
- You answer what you know
- Can skip questions if not applicable

**Phase 3: Enhancement**
- AI uses your answers to improve the task
- Updates name, notes, dates
- Creates subtasks if needed

**Phase 4: Preview**
- Shows you all proposed changes
- You approve or reject
- No changes until you approve

**Phase 5: Application**
- Applies approved changes
- Preserves original task name in notes
- Tags with "AI: Enhanced"

## Example Walkthrough

### Original Task
```
Name: "Launch website"
Notes: (empty)
Due Date: (none)
```

### Phase 1: AI Generates Questions
```
1. What is the target launch date or deadline?
2. What are the key features that must be ready for launch?
3. Who needs to approve the launch (stakeholders)?
4. What is the rollback plan if issues occur?
```

### Phase 2: You Answer
```
1. End of Q1 (March 31)
2. Homepage, login, payment processing, user dashboard
3. VP of Engineering and Product Manager
4. Can revert DNS, have staging backup
```

### Phase 3: AI Enhances
```
Analyzing answers and improving task...
```

### Phase 4: Preview Changes
```
AI suggests the following changes:

📝 NEW NAME:
Launch website by March 31 with core features

📅 DUE DATE: 2025-03-31

✅ SUBTASKS (5):
1. Complete and test core features (homepage, login, payment, dashboard)
2. Get approval from VP Engineering and Product Manager
3. Prepare rollback plan and document DNS revert process
4. Launch website and monitor for issues
5. Track success metrics for first week

📄 NOTES TO ADD:
Goal: Launch website with homepage, login, payment, and dashboard
Deadline: March 31 (end of Q1)
Approval Required: VP Engineering, Product Manager
Rollback Plan: DNS revert, staging backup available

💡 REASONING:
Added specific deadline to task name for clarity. Created subtasks to break down the launch process into actionable steps. Added context about approvals and rollback plan to notes.

[Apply Changes] [Cancel]
```

### Phase 5: Applied Changes
```
Task Enhanced Successfully!

✅ Updated task name
✅ Set due date
✅ Created 5 subtasks
✅ Added context to notes
✅ Tagged with "AI: Enhanced"
```

### Final Result
```
Name: Launch website by March 31 with core features
Due Date: March 31, 2025
Tags: AI: Enhanced

Notes:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🤖 AI-ENHANCED TASK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📅 Enhanced: 1/26/2025
📝 Original Name: Launch website

❓ CLARIFYING Q&A:

Q1: What is the target launch date or deadline?
A1: End of Q1 (March 31)

Q2: What are the key features that must be ready for launch?
A2: Homepage, login, payment processing, user dashboard

Q3: Who needs to approve the launch (stakeholders)?
A3: VP of Engineering and Product Manager

Q4: What is the rollback plan if issues occur?
A4: Can revert DNS, have staging backup

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 ENHANCED CONTEXT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Goal: Launch website with homepage, login, payment, and dashboard
Deadline: March 31 (end of Q1)
Approval Required: VP Engineering, Product Manager
Rollback Plan: DNS revert, staging backup available

Subtasks:
☐ Complete and test core features (homepage, login, payment, dashboard) [AI: Suggested]
☐ Get approval from VP Engineering and Product Manager [AI: Suggested]
☐ Prepare rollback plan and document DNS revert process [AI: Suggested]
☐ Launch website and monitor for issues [AI: Suggested]
☐ Track success metrics for first week [AI: Suggested]
```

## Question Types

### AI Focuses On

**1. Timing (Most Important)**
- When is this due?
- Are there dependencies or deadlines?
- When should you start?
- Is the timeline realistic?

**2. Scope (Most Important)**
- What exactly needs to be done?
- What's the specific deliverable?
- What's included/excluded?
- What does "done" look like?

**3. Success Criteria**
- How do you know it's complete?
- What does success look like?
- How will you measure it?
- What's the acceptance criteria?

**4. Realism & Avoiding Fuzzy Thinking**
- Is this achievable in the timeframe?
- Are there hidden complexities?
- What could go wrong?
- What are you not thinking about?

### Example Questions by Task Type

**Vague Task: "Fix the bug"**
```
1. Which bug? What's the bug ID or description?
2. What's the priority/severity?
3. When does this need to be fixed?
4. How will you verify the fix works?
```

**Complex Project: "Implement new feature"**
```
1. What is the feature and what problem does it solve?
2. What are the technical requirements?
3. When do stakeholders need this?
4. What testing is required before release?
```

**Meeting Prep: "Prepare for board meeting"**
```
1. When is the board meeting?
2. What topics will you present on?
3. What materials need to be prepared?
4. When should you start preparing?
```

## What Gets Updated

### Task Name
- **Updated if:** Current name is vague or missing key info
- **Not updated if:** Current name is already clear
- **Original preserved:** In notes under "Original Name"

### Due Date
- **Set if:** You provide a deadline in answers
- **Format:** YYYY-MM-DD
- **Realistic:** AI considers complexity

### Defer/Start Date
- **Set if:** You mention when to start
- **Useful for:** Tasks that shouldn't start yet
- **Example:** "Start 2 weeks before launch"

### Notes
- **Always updated** with:
  - Original task name
  - Q&A pairs
  - Enhanced context
  - Original notes (preserved)

### Subtasks
- **Created only if needed**
- Simple tasks: No subtasks, just update fields
- Complex tasks: 2-10 subtasks
- Tagged with "AI: Suggested"

### Tags
- **Always adds:** "AI: Enhanced"
- **Purpose:** Track which tasks were enhanced
- **Filter:** Create perspective to see all enhanced tasks

## Smart Decisions

### When AI Creates Subtasks

**Creates subtasks for:**
- Multi-step processes
- Complex projects
- Tasks with multiple phases
- Tasks requiring coordination

**Doesn't create subtasks for:**
- Simple, single-action tasks
- Already clear tasks
- Tasks that are just one step

**Example:**

```
"Call John" → No subtasks (simple)
"Launch website" → 5 subtasks (complex)
"Send email to team" → No subtasks (simple)
"Organize conference" → 8 subtasks (complex)
```

### When AI Updates Name

**Updates name for:**
- Vague names ("Website stuff" → "Launch marketing website by March 31")
- Missing key info ("Fix bug" → "Fix payment processing bug in checkout")
- Unclear scope ("Meeting" → "Prepare Q4 board meeting presentation")

**Doesn't update name for:**
- Already clear names
- Names with sufficient detail
- Names that are specific enough

## Benefits

### Forces Better Thinking
- ✅ Makes you think through the task
- ✅ Identifies gaps you didn't see
- ✅ Surfaces hidden complexities
- ✅ Helps avoid fuzzy thinking

### Captures Context
- ✅ Records your answers in notes
- ✅ Preserves decision-making
- ✅ Documents requirements
- ✅ Keeps everything in one place

### Creates Action Plan
- ✅ Breaks down complex tasks
- ✅ Sets realistic deadlines
- ✅ Defines clear deliverables
- ✅ Makes tasks actionable

### Saves Time
- ✅ Automated task enhancement
- ✅ No manual subtask creation
- ✅ Intelligent date setting
- ✅ Structured note formatting

## Best Practices

### 1. Use for Complex Tasks
**Good candidates:**
- Projects with multiple steps
- Tasks you're procrastinating on
- Vague or unclear tasks
- Tasks where you're unsure where to start

**Skip for:**
- Simple, clear tasks
- Already well-defined tasks
- Single-action items

### 2. Answer Thoughtfully
**Tips:**
- Take time to think through answers
- Be specific and concrete
- Mention constraints and dependencies
- Think about what could go wrong

**Example:**
```
❌ "Soon"
✅ "End of Q1 (March 31)"

❌ "Some features"
✅ "Homepage, login, payment, dashboard"
```

### 3. Review Preview Carefully
**Check:**
- Is the new name better?
- Are the dates realistic?
- Do the subtasks make sense?
- Is anything missing?

**You can:**
- Accept all changes
- Reject and try again
- Accept then edit manually

### 4. Iterate if Needed
**If preview isn't helpful:**
1. Cancel the changes
2. Add more context to task notes
3. Run the plugin again
4. Provide more detailed answers

### 5. Learn from Patterns
**Notice:**
- What questions AI asks
- What gaps you commonly have
- What makes tasks clearer
- How to write better tasks initially

## Comparison with v1

### AI Task Clarifier v1
- Analyzes multiple tasks at once
- Identifies problems
- Tags with "AI: Needs Improvement"
- Adds suggestions to notes
- **You** make the changes

### AI Task Clarifier v2
- Works on single task
- Asks clarifying questions
- Interactive Q&A
- **AI** makes the changes
- Preview before applying

### When to Use Each

**Use v1 when:**
- Reviewing many tasks
- Want to identify problems
- Want suggestions, not changes
- Prefer manual control

**Use v2 when:**
- Have a complex task
- Want interactive help
- Want AI to do the work
- Need to think through gaps

**Use both:**
1. Run v1 on 10 tasks → Identifies problems
2. Run v2 on each flagged task → Fixes them interactively

## Tips & Tricks

### 1. Prepare Before Running
**Have ready:**
- Rough idea of timeline
- Key requirements or deliverables
- Stakeholders involved
- Success criteria

### 2. Use for Planning
**Great for:**
- Weekly planning sessions
- Project kickoffs
- Quarterly goal setting
- Breaking down big initiatives

### 3. Combine with Other Plugins
**Workflow:**
1. **v2** to enhance and create subtasks
2. **Breakdown** to further break down subtasks
3. **v1** to review all subtasks for clarity

### 4. Track Effectiveness
**Questions to ask:**
- Are enhanced tasks easier to start?
- Do you complete them faster?
- Are deadlines more realistic?
- Is context more helpful?

### 5. Build Better Habits
**Learn to:**
- Ask yourself these questions upfront
- Write more specific task names
- Include context in notes
- Think through timing and scope

## Troubleshooting

### "No Questions Needed"
**Meaning:** AI thinks task is already clear
**Solutions:**
- Task might actually be clear!
- Try v1 instead for suggestions
- Add more context and try again

### Questions Don't Make Sense
**Possible causes:**
- Task is too vague for AI to understand
- Add more context to task notes first
- Try rewording task name

### Preview Changes Aren't Helpful
**What to do:**
- Cancel and try again
- Provide more detailed answers
- Add context to notes first
- Use v1 for suggestions instead

### Too Many/Few Subtasks
**Remember:**
- AI decides based on complexity
- You can edit after applying
- Can delete unnecessary subtasks
- Can add missing subtasks

## Advanced Usage

### For Project Planning
```
1. Create high-level project task
2. Run v2 to break it down
3. Run v2 on each subtask
4. Build complete project plan
```

### For Weekly Reviews
```
1. Review upcoming tasks
2. Run v2 on unclear tasks
3. Answer questions thoughtfully
4. Start week with clear plan
```

### For Goal Setting
```
1. Create quarterly goal task
2. Run v2 to clarify
3. Answer questions about success
4. Get actionable breakdown
```

## Summary

AI Task Clarifier v2:
- ✅ Interactive Q&A approach
- ✅ Asks 2-5 clarifying questions
- ✅ Uses your answers to enhance task
- ✅ Updates name, dates, notes
- ✅ Creates subtasks if needed
- ✅ Preview before applying
- ✅ Preserves original info
- ✅ Tags with "AI: Enhanced"

**Perfect for:**
- Complex tasks needing breakdown
- Vague tasks needing clarification
- Projects needing planning
- Tasks you're avoiding

**Start using it:**
1. Select a complex task
2. Run "AI Task Clarifier v2"
3. Answer the questions
4. Review and approve changes
5. Start working with clarity!

🚀 Transform vague ideas into actionable plans!

