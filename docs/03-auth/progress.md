---
branch: 03-auth
student: "Korn"
group: ""
date: "2026-03-21"
mode: "AI Mentor"
---

# Progress: 03-auth — Who Posted This?

## Branch 03-auth
### Checkpoint 1: belongs_to Meaning
- Explained correctly:
- Mentioned foreign key:

### Checkpoint 2: dependent :destroy
- Correct answer:
- Knew about :nullify alternative:

### Checkpoint 3: before_action
- Explained except clause:

### Interaction Log
- [11:15] Korn started 03-auth, installed Devise, and hit a NotNullViolation in migration.
- [11:15] type: how-to
- [11:15] independence: tried-first
- [11:27] interaction: Korn fixed the migration by removing the existing record. Asked him about model associations.
- [11:27] type: why
- [11:27] independence: tried-first
- [11:30] interaction: Explained 'user:references' in depth (shorthand for adding column, index, and FK).
- [11:30] type: why
- [11:30] independence: asked-directly
- [11:31] interaction: Explained naming convention (category:references -> category_id).
- [11:31] type: why
- [11:31] independence: asked-directly
- [11:32] interaction: Clarified that AddCategoryToPosts is the migration's name and urged Korn to finish model associations.
- [11:32] type: how-to
- [11:32] independence: tried-first
- [11:33] interaction: Korn is editing app/models/post.rb. Clarified that he is now working in the root folder rather than in myapp/.
- [11:33] type: how-to
- [11:33] independence: tried-first
- [11:34] interaction: Guided Korn back into his myapp/ models to finish adding belongs_to and has_many. Asked about dependent: :destroy.
- [11:34] type: why
- [11:34] independence: tried-first
- [11:37] interaction: Korn added the relationships. Instructed him to lock down the controller with before_action.
- [11:37] type: how-to
- [11:37] independence: tried-first

### Branch Summary
- started: "11:15"
- finished:
- completed:
- total_questions:
- independence_score:
- understanding_score:
- curiosity_score:
