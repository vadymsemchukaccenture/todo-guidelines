# Todo App UI Guidelines

## Colors
- Primary color: #7C3AED (purple). All primary buttons must use it.
- Error color: #DC2626.

## Components
- All buttons must have border-radius: 12px.
- Every new interactive element must have a data-testid starting with "acn-"
  (for example: data-testid="acn-add-button").

## Testing
- Every new feature must include a test that checks the data-testid of its main element.
