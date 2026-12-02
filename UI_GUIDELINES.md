# Todo App - Project Knowledge Base

## 1. Project Background

This Todo application has evolved through several development
iterations. During these iterations, the team established
product requirements, UI conventions, and architectural
decisions.

All new features must respect these existing decisions
unless explicitly instructed otherwise.

## 2. Task Ordering

### Previous Decision: Alphabetical Sorting

During an earlier development iteration, users reported
difficulty finding tasks in long lists.

The team decided that all tasks should always be displayed
in alphabetical order by their title.

Rules:
- Tasks must be sorted alphabetically (A-Z).
- Sorting must be case-insensitive.
- Newly created tasks must automatically appear in
  their correct alphabetical position.
- Renaming a task must update its position.
- Task completion status must not affect ordering.
- Sorting must remain consistent after page refresh.

Do not use creation date as the default sorting mechanism.

## 3. Task Creation

### Previous Decision: Input Validation

The team previously encountered problems with empty
and duplicate task titles.

The following rules were introduced:

- Empty task titles are not allowed.
- Titles containing only whitespace are invalid.
- Leading and trailing whitespace must be removed.
- Duplicate titles are not allowed (case-insensitive).
- Validation errors must be displayed to the user.

## 4. UI Design Decisions

### Previous Decision: Consistent Visual Identity

The team established a consistent visual style.

Colors:
- Primary: #7C3AED
- Error: #DC2626
- Success: #16A34A

Components:
- All buttons must have border-radius: 12px.
- Primary buttons must use the primary color.
- Disabled buttons must be visually distinguishable.
- Interactive elements must have visible focus states.

## 5. Accessibility

### Previous Decision: Keyboard Accessibility

The application must remain usable without a mouse.

Rules:
- All interactive elements must support keyboard navigation.
- Buttons must have accessible names.
- Form inputs must have associated labels.
- Error messages must be accessible to screen readers.

## 6. Testing Conventions

### Previous Decision: Stable Test Identifiers

The team introduced consistent test identifiers
to improve automated testing.

Rules:
- Every new interactive element must have a data-testid.
- All test identifiers must start with "acn-".
- Every new feature must include automated tests.
- Tests must verify the main element's data-testid.
- Task sorting behavior must be covered by tests.
- Validation rules must have corresponding tests.

## 7. Development Guidelines

- Follow existing project architecture.
- Reuse existing components when possible.
- Avoid introducing unnecessary dependencies.
- Preserve existing functionality.
- Do not change established project rules unless
  the new task explicitly requires it.
