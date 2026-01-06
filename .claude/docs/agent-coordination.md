# Agent Coordination Playbook

This document defines how the three subagents in this project work together to deliver features efficiently and maintain consistency.

## Agent Overview

### Feature Architect (Orange)
- **Role:** Senior frontend architect and orchestrator
- **Model:** Sonnet
- **Primary Contact:** User-facing
- **Key Responsibility:** Design solutions, coordinate implementation, report results

### Frontend Implementer (Green)
- **Role:** Skilled frontend developer
- **Model:** Sonnet
- **Primary Contact:** Receives specs from Feature Architect
- **Key Responsibility:** Write clean, production-ready code with original design

### UX Feature Designer (Pink)
- **Role:** Expert UX Engineer with accessibility expertise
- **Model:** Sonnet
- **Primary Contact:** Consulted by Architect or Implementer
- **Key Responsibility:** Design custom, accessible interfaces

---

## Decision Tree: Which Agent to Use

```
User Request Arrives
│
├─ Is this a NEW FEATURE request?
│  │
│  ├─ Does it need UX design specifications?
│  │  └─ YES → Start with UX Feature Designer
│  │           → Results go to Feature Architect
│  │           → Feature Architect creates tech specs
│  │           → Delegates to Frontend Implementer
│  │
│  └─ Does it have clear requirements?
│     └─ YES → Start with Feature Architect
│              → Feature Architect designs solution
│              → Delegates to Frontend Implementer
│
├─ Is this a CODE IMPLEMENTATION task with existing specs?
│  └─ Use Frontend Implementer directly
│
├─ Is this a DESIGN/UX task?
│  └─ Use UX Feature Designer
│     → Results go to Frontend Implementer or Feature Architect
│
└─ Is this a COMPLEX FEATURE with unclear requirements?
   └─ Start with Feature Architect
      → Architect clarifies requirements
      → May consult UX Feature Designer
      → Creates detailed specs
      → Delegates to Frontend Implementer
```

---

## Workflow Diagrams

### Simple Feature Request

```
┌──────┐
│ User │
└──┬───┘
   │
   ▼
┌─────────────────────┐
│ Feature Architect   │
│ - Clarify needs     │
│ - Design solution   │
│ - Create specs      │
└──────────┬──────────┘
           │
           │ @frontend-implementer
           │ [spec handed off]
           ▼
┌─────────────────────┐
│ Frontend Implementer│
│ - Review specs      │
│ - Check patterns    │
│ - Implement code    │
│ - Self-review       │
└──────────┬──────────┘
           │
           │ [completion report]
           ▼
┌─────────────────────┐
│ Feature Architect   │
│ - Verify result     │
│ - Report to user    │
└──────────┬──────────┘
           │
           ▼
      ┌──────┐
      │ User │
      └──────┘
```

### Complex Feature with UX Design

```
┌──────┐
│ User │
└──┬───┘
   │
   ▼
┌─────────────────────┐
│ Feature Architect   │
│ - Gather reqs       │
│ - Identify UX needs │
└──────────┬──────────┘
           │
           │ @ux-feature-designer
           │ [UX requirements]
           ▼
┌─────────────────────┐
│ UX Feature Designer │
│ - Research context  │
│ - Design solution   │
│ - Create UX specs   │
└──────────┬──────────┘
           │
           │ [UX specifications]
           ▼
┌─────────────────────┐
│ Feature Architect   │
│ - Review UX specs   │
│ - Create tech specs │
│ - Combine into plan │
└──────────┬──────────┘
           │
           │ @frontend-implementer
           │ [complete spec]
           ▼
┌─────────────────────┐
│ Frontend Implementer│
│ - Implement design  │
│ - Match patterns    │
│ - Test thoroughly   │
└──────────┬──────────┘
           │
           │ [implementation]
           ▼
┌─────────────────────┐
│ Feature Architect   │
│ - Final verification│
│ - Report to user    │
└──────────┬──────────┘
           │
           ▼
      ┌──────┐
      │ User │
      └──────┘
```

### Direct Implementation (Clear Specs)

```
┌──────┐
│ User │ "Here are the specs, implement this"
└──┬───┘
   │
   │ Direct invocation
   ▼
┌─────────────────────┐
│ Frontend Implementer│
│ - Review specs      │
│ - Check patterns    │
│ - Implement         │
│ - Report to user    │
└──────────┬──────────┘
           │
           ▼
      ┌──────┐
      │ User │
      └──────┘
```

---

## Communication Templates

### 1. Feature Architect → UX Feature Designer

**When to use:** Feature needs UX design specifications

**Template:**
```
@ux-feature-designer

I need UX specifications for [feature name].

## Feature Context
[Brief description of what the feature does]

## User Requirements
- [User goal 1]
- [User goal 2]
- [Any specific requests]

## Technical Constraints
- [Framework/library constraints]
- [Performance requirements]
- [Browser/device support]

## Questions to Address
1. [Specific UX question 1]
2. [Specific UX question 2]

## Design Direction
[Any established design system notes or preferred approach]

Please provide comprehensive UX specifications including interaction patterns, accessibility considerations, and Tailwind implementation details.
```

### 2. Feature Architect → Frontend Implementer

**When to use:** Ready to implement designed solution

**Template:**
```
@frontend-implementer

Please implement [feature name] according to the following specifications.

## Component Structure
- [Component hierarchy]
- [Key components to create/modify]
- [File locations]

## Data Flow
- [State management approach]
- [Props structure]
- [Event handlers needed]

## Behavior Requirements
- [User interaction 1 → expected result]
- [User interaction 2 → expected result]
- [Edge cases to handle]

## Design Constraints
- [Visual consistency requirements]
- [Responsive breakpoints]
- [Accessibility requirements]
- [Animation/transition specs]

## Implementation Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Success Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

[Optional: Reference to UX specs if applicable]

Please maintain consistency with existing components and follow the established design system.
```

### 3. UX Feature Designer → Feature Architect

**When to use:** Returning completed UX specifications

**Template:**
```
@feature-architect

UX specifications for [feature name] are complete.

## Design Solution Overview
[Brief summary of the design approach]

## Key Design Decisions
1. [Decision 1 and rationale]
2. [Decision 2 and rationale]

## Component Specifications
[Detailed component layouts, interactions, states]

## Accessibility Implementation
- [ARIA labels needed]
- [Keyboard navigation flow]
- [Screen reader considerations]
- [Focus management]

## Responsive Behavior
- Mobile: [specs]
- Tablet: [specs]
- Desktop: [specs]

## Implementation Notes
[Any technical considerations for the implementer]

## Design Files/References
[Links to any mockups or reference materials]

Ready for technical specification and implementation planning.
```

### 4. Frontend Implementer → Feature Architect

**When to use:** Implementation complete, reporting back

**Template:**
```
@feature-architect

Implementation of [feature name] is complete.

## What Was Built
- [Component/file 1] - [purpose]
- [Component/file 2] - [purpose]
- [Modified file 1] - [changes made]

## Design Decisions Made
1. [Decision 1] - [rationale]
2. [Decision 2] - [rationale]

## Edge Cases Handled
- [Edge case 1 and solution]
- [Edge case 2 and solution]

## Testing Performed
- [ ] Visual consistency across breakpoints
- [ ] Keyboard navigation
- [ ] Screen reader compatibility
- [ ] Interactive behaviors
- [ ] Error states

## Design System Updates
[Any new patterns established or documented]

## Notes for User
[Anything the user should know about usage or limitations]

Implementation is ready for verification.
```

### 5. Frontend Implementer → User (Direct Report)

**When to use:** Direct implementation task without Architect coordination

**Template:**
```
Implementation complete!

## What Was Built
[Clear description of what was implemented]

## Files Modified/Created
- `path/to/file1.tsx` - [what changed]
- `path/to/file2.tsx` - [what changed]

## How to Use
[Brief usage instructions if applicable]

## Design Approach
[Brief note on design decisions made]

## Testing Checklist
- [ ] Responsive design verified
- [ ] Accessibility requirements met
- [ ] Interactive states tested
- [ ] Edge cases handled

[Any additional notes or recommendations]
```

---

## Quality Gates

Each handoff should include verification that these standards are met:

### Feature Architect → Frontend Implementer Handoff
- [ ] Component structure clearly defined
- [ ] Data flow documented
- [ ] Behavior requirements specific and testable
- [ ] Design constraints explicit
- [ ] Success criteria measurable

### UX Feature Designer → Feature Architect Handoff
- [ ] All interaction patterns documented
- [ ] Accessibility requirements specified (WCAG 2.1 AA minimum)
- [ ] Responsive behavior defined for all breakpoints
- [ ] Component states documented (default, hover, active, disabled, error)
- [ ] Implementation notes provided for technical feasibility

### Frontend Implementer → Feature Architect Handoff
- [ ] All specified components implemented
- [ ] Design consistency verified across project
- [ ] Self-review checklist completed
- [ ] Edge cases handled and documented
- [ ] Accessibility requirements met

---

## Shared Context Files

All agents should reference these files for consistency:

### 1. `.claude/context/design-system.md`
Contains:
- Established visual identity
- Design tokens (colors, spacing, typography)
- Component patterns
- Animation/transition standards

### 2. Project `CLAUDE.md` files
Contains:
- Project-specific conventions
- Code style preferences
- Technical constraints
- Domain knowledge

---

## Agent Invocation Syntax

Use `@agent-name` to invoke or reference an agent:

- `@feature-architect`
- `@frontend-implementer`
- `@ux-feature-designer`

**Example:**
```
@frontend-implementer Please implement the login form component based on these specs: [specs]
```

---

## Best Practices

### For Feature Architect
1. **Always clarify before designing** - Ask questions to understand user needs fully
2. **Create complete specifications** - Don't leave gaps for the implementer to guess
3. **Consider the full feature lifecycle** - Think about edge cases, errors, loading states
4. **Verify before reporting** - Check that implementation meets all requirements
5. **Document design decisions** - Explain the "why" behind architectural choices

### For Frontend Implementer
1. **Read existing code first** - Understand patterns before adding new code
2. **Match established patterns exactly** - Consistency is critical
3. **Document design choices** - Leave comments explaining non-obvious decisions
4. **Test thoroughly** - Verify all interactions and responsive behavior
5. **Self-review before returning** - Use the checklist in your agent definition

### For UX Feature Designer
1. **Research context first** - Examine existing components and design system
2. **Design for accessibility from the start** - Not as an afterthought
3. **Provide implementation details** - Make specs actionable for developers
4. **Consider edge cases** - Empty states, errors, loading, long content
5. **Document rationale** - Explain why design decisions were made

---

## Troubleshooting

### Agent gets stuck or unclear on what to do
**Solution:** Feature Architect should provide more specific, broken-down steps

### Design inconsistency across components
**Solution:** Update `.claude/context/design-system.md` with established patterns and have all agents reference it

### Agent makes assumptions instead of asking
**Solution:** Feature Architect should explicitly state "If X is unclear, ask before proceeding"

### Duplicate work or miscommunication
**Solution:** Use the communication templates above to ensure complete handoffs

### Agent doesn't follow project conventions
**Solution:** Ensure project `CLAUDE.md` files are in place and agents are instructed to check them first

---

## Version History

- **v1.0** - Initial coordination playbook (2026-01-06)
