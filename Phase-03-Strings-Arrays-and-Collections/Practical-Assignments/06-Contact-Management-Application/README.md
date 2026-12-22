# Assignment 06: Contact Management Application

## Objective
Build a menu-driven contact manager with add, search, update, delete, and list features.

## Concepts
OOP, encapsulation, ArrayList/HashMap, validation, searching, sorting.

## Contact fields
- `name`
- `phoneNumber`
- `email` (optional)
- Optional: `address`

## Functional requirements
1. Add a contact.
2. Search by name or phone number.
3. Update contact details.
4. Delete a contact.
5. List all contacts alphabetically.
6. Prevent duplicate phone numbers.
7. Validate phone number and email format at a basic level.
8. Handle empty search results and empty contact lists.

## Suggested design
- `Contact`: represents one contact.
- `ContactBook`: stores and manages contacts.
- `ContactValidator`: validates user input.
- `Main`: menu and console interaction.

## Data structure choice
A `Map<String, Contact>` keyed by normalised phone number gives expected `O(1)` lookup by phone. A separate list or secondary index may be used for name search. Explain the trade-off in your README.

## Acceptance criteria
- [ ] Phone number is the unique identifier.
- [ ] Search is case-insensitive for names.
- [ ] Updates preserve uniqueness.
- [ ] Delete reports whether a contact was found.
- [ ] Listing order is deterministic.
- [ ] Invalid input does not crash the application.

## Extension
Persist contacts to a CSV file and load them at startup.
