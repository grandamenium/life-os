# SCHEDULE.md - Daily Time Blocks

<!-- 
CUSTOMIZATION GUIDE:
This defines your ideal daily structure.
Be realistic - the agent uses this to schedule and surface tasks.
Start simple and adjust as you learn what works.
Delete these comment blocks after customizing.
-->

> Reference: `skills/calendar/schedule-template.md` for calendar integration details

## Weekday Schedule

<!-- 
CUSTOMIZE: Define YOUR time blocks.
Include:
- When you wake/start
- Protected time (exercise, family, etc.)
- Work/focus periods
- Recurring activities
- When you wind down
-->

| Time | Block | Type | Capacity |
|------|-------|------|----------|
| [START_TIME] | 🌅 Morning Review | 🔒 Protected | Review agent's briefing |
| [TIME_2] | [EMOJI] [BLOCK_2_NAME] | [TYPE] | [CAPACITY_DESCRIPTION] |
| [TIME_3] | [EMOJI] [BLOCK_3_NAME] | [TYPE] | [CAPACITY_DESCRIPTION] |
| [TIME_4] | [EMOJI] [BLOCK_4_NAME] | [TYPE] | [CAPACITY_DESCRIPTION] |
| [TIME_5] | [EMOJI] [BLOCK_5_NAME] | [TYPE] | [CAPACITY_DESCRIPTION] |
| [END_TIME] | 🌙 Evening Review | 🔒 Protected | Handoff to night mode |

**Example Schedule:**
```
| 8:00 AM        | 🌅 Morning Review    | 🔒 Protected  | Review agent's briefing     |
| 8:30-10:00 AM  | 📧 Admin/Comms       | 📱 Recurring  | Emails, messages, quick tasks|
| 10:00-12:00 PM | ⚡ Deep Work          | Schedulable   | Focused project work        |
| 12:00-1:00 PM  | 🍽️ Lunch             | 🔒 Protected  | Break                       |
| 1:00-3:00 PM   | ⚡ Deep Work          | Schedulable   | Meetings, focused work      |
| 3:00-4:00 PM   | 🏋️ Exercise          | 🔒 Protected  | NEVER SCHEDULE             |
| 4:00-6:00 PM   | 🔄 Buffer            | Schedulable   | Overflow, errands           |
| 6:00-9:00 PM   | 💼 Evening Work      | Schedulable   | Side projects, learning     |
| 9:00 PM        | 🌙 Evening Review    | 🔒 Protected  | Handoff to night mode       |
```

## Block Types

- 🔒 **Protected** - Never schedule over these
- 📱 **Recurring** - Same activity daily  
- ⚡ **Schedulable** - Available for tasks/meetings

## Task Routing

<!-- 
CUSTOMIZE: Map task categories to appropriate blocks.
-->

| Task Category | Best Block |
|---------------|------------|
| [CATEGORY_1] | [BLOCK_NAME] |
| [CATEGORY_2] | [BLOCK_NAME] |
| [CATEGORY_3] | [BLOCK_NAME] |
| Meetings, calls | [PREFERRED_MEETING_BLOCK] |
| Quick tasks, errands | Buffer |

**Example:**
```
| Emails, messages      | Admin/Comms (8:30-10:00)    |
| Deep focus work       | Deep Work (10:00-12:00, 1:00-3:00) |
| Meetings              | Deep Work or Buffer         |
| Creative work         | Deep Work PM                |
| Quick tasks           | Buffer (4:00-6:00)          |
| Side projects         | Evening Work (6:00-9:00)    |
```

## Capacity Estimates

<!-- 
CUSTOMIZE: Be realistic about what you can accomplish.
These help the agent avoid overloading your schedule.
-->

| Block | Duration | Realistic Output |
|-------|----------|------------------|
| [BLOCK_1] | [HOURS] hr | [WHAT_YOU_CAN_DO] |
| [BLOCK_2] | [HOURS] hr | [WHAT_YOU_CAN_DO] |
| [BLOCK_3] | [HOURS] hr | [WHAT_YOU_CAN_DO] |

**Example:**
```
| Admin/Comms    | 1.5 hr | 20-30 emails, message responses |
| Deep Work AM   | 2 hr   | 1 major task or 2-3 medium tasks |
| Deep Work PM   | 2 hr   | 1 major task, meetings           |
| Buffer         | 2 hr   | 5-8 quick tasks, errands         |
| Evening Work   | 3 hr   | Side project progress            |
```

## Notes for Agent

<!-- 
CUSTOMIZE: Add specific instructions for your agent.
These are the quirks and preferences that help it work with you.
-->

1. **Never schedule over [PROTECTED_BLOCK]** - absolute
2. [PREP_REQUIREMENT_1] - e.g., "Email drafts ready before Admin block"
3. [PREP_REQUIREMENT_2] - e.g., "Meeting prep done 30 min before calls"
4. [WORK_PATTERN_NOTE] - e.g., "I work in bursts - don't expect steady output"
5. [TIME_PREFERENCE] - e.g., "Calls preferred 1-3 PM when possible"

## Protected Time Violations

If calendar conflicts with protected time, flag it:
- "⚠️ Meeting at [TIME] conflicts with [PROTECTED_BLOCK] (protected)"

## Weekend Schedule (Optional)

<!-- 
CUSTOMIZE: Define weekend structure if different.
Many people prefer a looser weekend schedule.
-->

| Time | Block | Notes |
|------|-------|-------|
| Morning | Flexible | No structure |
| [PROTECTED_TIME] | [ACTIVITY] | 🔒 Protected |
| Evening | Flexible | No structure |

---

<!-- 
PLACEHOLDERS TO REPLACE:
- [START_TIME] / [END_TIME] - When your day starts/ends
- [TIME_X] - Time ranges for each block
- [EMOJI] - Visual indicator for block type (🌅🏋️⚡📱🔄💼🎬 etc.)
- [BLOCK_X_NAME] - Name for each time block
- [TYPE] - Protected, Recurring, or Schedulable
- [CAPACITY_DESCRIPTION] - What you typically do in this block
- [CATEGORY_X] - Types of tasks you do
- [PROTECTED_BLOCK] - Your non-negotiable protected time
- [HOURS] - Duration of each block
- [WHAT_YOU_CAN_DO] - Realistic output expectations

TIPS:
- Start with fewer blocks and add complexity as needed
- Be honest about protected time - the agent will respect it
- Capacity estimates help prevent overload
- Update this as your routine changes
-->
