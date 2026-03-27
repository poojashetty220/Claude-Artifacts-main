<!-- Created by Pooja Shetty -->
Document the feature described by the user or identified in the current context.

Follow these steps:

1. **Understand the feature**: Read the relevant source files to understand what the feature does, its inputs/outputs, and how it integrates with the rest of the codebase.

2. **Identify the scope**: Determine which files, functions, classes, or modules are part of this feature.

3. **Write the documentation** covering:
   - **Overview**: What the feature does and why it exists.
   - **Usage**: How to use it (with code examples where applicable).
   - **Parameters / Configuration**: Any inputs, options, or environment variables.
   - **Behavior**: Key behaviors, edge cases, and error handling.
   - **Dependencies**: Other modules or services it relies on.

4. **Choose the right location**:
   - If a relevant `.md` file already exists, update it.
   - If inline code comments are more appropriate (e.g., complex logic), add them directly in the source.
   - Otherwise, create a new `docs/<feature-name>.md` file.

5. **Keep it concise**: Write for a developer who is new to this area. Avoid restating what the code already makes obvious.

$ARGUMENTS
