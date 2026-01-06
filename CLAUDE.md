# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **Claude Code Agent Configuration Repository** designed to provide a specialized multi-agent system for frontend development. It contains custom agent definitions and coordination workflows that enable sophisticated, design-focused feature development.

## Architecture Overview

### Multi-Agent System

This repository implements a **three-agent workflow** for frontend development:

1. **Feature Architect** (Orange) - Entry point for user requests
   - Gathers requirements and clarifies ambiguity
   - Designs technical solutions and component architecture
   - Coordinates other agents
   - Reports results to users

2. **Frontend Implementer** (Green) - Code implementation specialist
   - Translates specifications into production code
   - Maintains visual consistency across components
   - Creates **distinctive, non-generic designs** (primary directive)
   - Follows established design patterns religiously

3. **UX Feature Designer** (Pink) - Design specification expert
   - Creates accessible, custom-styled interfaces
   - Provides comprehensive Tailwind CSS specifications
   - Ensures WCAG 2.1 AA compliance
   - Designs original visual experiences

### Key Files Structure

```
.claude/
├── agents/
│   ├── feature-architect.md       # Orchestration agent definition
│   ├── frontend-implementer.md    # Implementation agent definition
│   └── ux-feature-designer.md     # UX design agent definition
├── context/
│   └── design-system.md           # Living design system documentation
└── docs/
    └── agent-coordination.md      # Agent workflow and communication protocols
```

## Agent Coordination Workflow

### Decision Tree

**For new feature requests:**
1. User → Feature Architect (always start here)
2. Feature Architect assesses if UX design specs are needed
3. If yes: Feature Architect → UX Feature Designer → Feature Architect → Frontend Implementer
4. If no: Feature Architect → Frontend Implementer directly

**For clear implementation tasks:**
- User can directly invoke Frontend Implementer

**For UX/design tasks:**
- User can directly invoke UX Feature Designer

### Invocation Syntax

Use `@agent-name` notation in agent-to-agent communication:
- `@feature-architect`
- `@frontend-implementer`
- `@ux-feature-designer`

## Critical Design Philosophy

### Anti-Generic Templates Mandate

**The primary directive for all frontend work:** Components must NEVER look generic or template-like.

**Forbidden patterns:**
- Default rounded corners everywhere (`rounded-lg`)
- Generic card shadows (`shadow-md`)
- Standard blue buttons with white text
- Cookie-cutter spacing
- Predictable hover effects
- Generic gradient backgrounds

**Required approach:**
- Choose a distinctive design direction (brutalist, glassmorphic, neo-morphic, editorial, etc.)
- Establish a consistent design language in the FIRST component
- Document all design decisions in component comments and `.claude/context/design-system.md`
- Religiously match established patterns in ALL subsequent components

### Design Consistency Protocol

**First Component:**
1. Establish complete visual system (borders, shadows, spacing, animations, colors, typography)
2. Document choices at the top of the component with a DESIGN SYSTEM FOUNDATION comment
3. Update `.claude/context/design-system.md` with all patterns

**Every Subsequent Component:**
1. Read existing components first
2. Extract established patterns (exact border radius values, shadow approach, spacing multipliers, colors, animation durations)
3. Match those patterns exactly - consistency is non-negotiable
4. Never deviate from established color palette, spacing rhythm, or interaction patterns

## Shared Context Files

All agents reference these files for consistency:

### `.claude/context/design-system.md`
- Central source of truth for visual identity
- Contains: color palette, typography, spacing, borders, shadows, animations, component patterns
- **Must be updated** when first component is created
- **Must be consulted** before implementing any component

### `agent-coordination.md`
- Workflow diagrams for agent handoffs
- Communication templates between agents
- Quality gates for each handoff
- Best practices for each agent

## Communication Templates

### Feature Architect → Frontend Implementer

Must include:
- Component structure (hierarchy, key components, file locations)
- Data flow (state management, props, event handlers)
- Behavior requirements (interactions → expected results, edge cases)
- Design constraints (consistency requirements, responsive breakpoints, accessibility, animations)
- Implementation steps (ordered tasks)
- Success criteria (measurable checklist)

### Frontend Implementer → Feature Architect

Must include:
- What was built (components/files and their purposes)
- Design decisions made (with rationale)
- Edge cases handled
- Testing performed (visual consistency, keyboard navigation, screen reader, interactive behaviors, error states)
- Design system updates (new patterns established)

## Quality Standards

### For All Frontend Implementation

**Code Quality:**
- TypeScript with comprehensive types
- Functional programming patterns
- Components under 200 lines (extract when larger)
- Custom hooks/composables for reusable logic
- Semantic HTML
- Error boundaries and proper error handling
- Meaningful comments for complex logic and design decisions

**Accessibility (Non-Negotiable):**
- WCAG 2.1 AA minimum compliance
- 4.5:1 contrast for normal text, 3:1 for large text
- Keyboard navigation with visible focus states
- ARIA labels and semantic HTML
- 44px × 44px minimum touch targets
- Screen reader compatibility
- `motion-reduce` support in all animations

**Responsive Design:**
- Mobile-first approach
- Test at 320px (mobile), 768px (tablet), 1024px+ (desktop)
- Appropriate breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px), 2xl (1536px)

### Self-Review Checklist (Required)

Before completing ANY implementation:
- [ ] Does this look generic? (If yes, redesign immediately)
- [ ] Is it perfectly consistent with other components?
- [ ] Are all interactions smooth and polished?
- [ ] Does the design have clear personality and originality?
- [ ] Would a user recognize this as custom-designed?
- [ ] Are there thoughtful micro-interactions?
- [ ] Is it responsive and accessible?
- [ ] Have I followed project conventions from CLAUDE.md?
- [ ] Is the code clean, typed, and well-commented?

## Tailwind Usage for Original Design

Use Tailwind as a tool, not a template. Combine utilities creatively:

**Bad (Generic):**
```tsx
<button className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg shadow-md">
```

**Good (Original):**
```tsx
<button className="bg-slate-900 hover:bg-slate-800 text-amber-400 px-6 py-3
                   border-2 border-amber-400 hover:border-amber-300
                   font-bold tracking-wide uppercase text-sm
                   transition-all duration-150 hover:translate-y-[-2px]
                   shadow-[4px_4px_0px_0px_rgba(251,191,36,0.3)]">
```

Recommend custom Tailwind configurations for established design systems.

## Best Practices by Agent

### Feature Architect
1. Always clarify requirements before designing
2. Create complete specifications (no gaps for guessing)
3. Consider full feature lifecycle (edge cases, errors, loading states)
4. Verify implementation meets all requirements before reporting to user
5. Document design decisions with rationale

### Frontend Implementer
1. **Read existing code first** - understand patterns before adding new code
2. Match established patterns exactly - consistency is critical
3. Document design choices in comments
4. Test thoroughly (all interactions, responsive behavior)
5. Self-review using checklist before returning work

### UX Feature Designer
1. Research context first - examine existing components and design system
2. Design for accessibility from the start (not as an afterthought)
3. Provide implementation details - make specs actionable
4. Consider edge cases (empty states, errors, loading, long content)
5. Document rationale for design decisions

## Version History

This multi-agent setup was established on 2026-01-06 with the initial commit "set up agents".
