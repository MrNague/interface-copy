---
name: interface-copy
description: Write or revise product UI text for buttons, navigation, form labels, validation errors, confirmations and empty states. Use when wording must match actual behavior and fit the product's language and space.
---

# Interface copy

Read the screen in task order. Identify the user's goal, the object being changed, the available actions and the actual outcome of each action. Use the product's terms, locale and established level of formality. Inspect the relevant states or component when available. Ask for clarification if an unknown behavior would materially change the wording.

## Write for the moment

- **Navigation and fields.** Use familiar names for destinations and persistent labels for inputs. Put required formats or units where the user needs them before entering a value. Include examples only when they resolve ambiguity.
- **Buttons.** Name the action and, when needed, its object. Distinguish saving a draft, submitting it for review and publishing it. Use the same verb for the same action throughout the flow.
- **Errors.** Identify the affected item, describe the known problem and give a recovery action the product supports. Avoid guessing the cause or promising that data was saved. Attach field-specific guidance to the field.
- **Empty states.** Distinguish a first visit, a valid search with zero matches and a failed load. On a filtered screen, “No departures match these filters” can pair with “Clear filters” if that control exists. A load failure calls for a separate message and any available recovery action.
- **Confirmations and progress.** Say what changed or is still happening. For an irreversible action, name its scope before the user commits. Reserve success wording for a confirmed result.

## Check the strings together

Read each label beside its neighbors. Remove copy the layout already makes obvious. Keep essential context in visible text and give icon-only controls an accessible name describing their action. Respect supplied character limits, plural rules, interpolation syntax and meaningful distinctions between locales. Check long values and small screens when a rendered interface is available.

Return paste-ready strings in the requested format. For a single control, give the preferred wording directly. For several states, map each state or existing translation key to its proposed text. Preserve keys and placeholders exactly when editing locale files. Include rationale only for decisions whose meaning would otherwise be unclear.
