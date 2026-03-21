---
branch: 05-comments
student: "Korn"
group: ""
date: "2026-03-21"
mode: "AI Mentor"
---

# Progress: 05-comments

## Branch 05-comments
### Checkpoint 1: belongs_to in DB
- Mentioned post_id column: [✅]
- Mentioned foreign key: [✅]

### Checkpoint 2: Why Remove Routes
- Understood defense in depth: [✅]

### Checkpoint 3: dependent :destroy
- Correct answer: [✅]
- Knew about :nullify:

### Challenge: Write Test
- Completed without hints: [❌]
- Hints used: [1]
- Test passes: [✅]

### Interaction Log
- [14:20] Korn switched to 05-comments. Started the topic of Relationships and business decisions.
- [14:20] type: why
- [14:20] independence: tried-first
- [14:28] interaction: Korn tried to add post_params to the Model. Explained that params belong in the Controller and asked him to move it.
- [14:28] type: bug
- [14:28] independence: tried-first
- [14:32] interaction: Korn finished the Publish UI and moved to Comments. Asked for prediction on reference column names.
- [14:32] type: why
- [14:32] independence: tried-first
- [14:41] interaction: Korn confirmed business logic: comment belongs_to post and user.
- [14:41] type: why
- [14:41] independence: tried-first
- [14:42] interaction: Korn identified user_id and post_id as connection columns.
- [14:42] type: concept
- [14:42] independence: tried-first
- [14:43] interaction: Korn ran scaffold and migrate, confirmed columns in schema.rb.
- [14:43] type: how-to
- [14:43] independence: tried-first
- [14:46] interaction: Korn added has_many :comments and explained dependent: :destroy.
- [14:46] type: why
- [14:46] independence: tried-first
- [14:46] interaction: Korn asked "What's next?".
- [14:46] type: how-to
- [14:46] independence: asked-directly
- [14:51] interaction: Korn explained why routes are better. Added except: to routes.rb (syntax error).
- [14:51] type: why
- [14:51] independence: tried-first
- [14:54] interaction: Korn fixed routes and before_action (removed only: entirely), deleted view file.
- [14:54] type: how-to
- [14:54] independence: tried-first
- [14:56] interaction: Korn changed before_action to except: [:index, :show] and used current_user.build. (Bugs: set_comment on create/new, and missing authenticate_user!).
- [14:56] type: bug
- [14:56] independence: tried-first
- [14:58] interaction: Korn used except: [:destroy, :show] (wrong logic, will break everything else).
- [14:58] type: bug
- [14:58] independence: tried-first
- [15:00] interaction: Korn fixed before_action to only: [:destroy, :show]. Corrected logic.
- [15:00] type: how-to
- [15:00] independence: tried-first
- [15:04] interaction: Korn asked how to show comments in views/posts/show.html.erb.
- [15:04] type: how-to
- [15:04] independence: asked-directly
- [15:06] interaction: Korn added comments list to views/posts/show.html.erb. Asked how to add comment form.
- [15:06] type: how-to
- [15:06] independence: asked-directly
- [15:23] interaction: Korn fixed comment_params (permitted now). Commenting works. Asked what's next.
- [15:23] type: how-to
- [15:23] independence: tried-first
- [15:30] interaction: Korn tried writing the challenge test. Encountered NameError and RecordInvalid. Asked for syntax help.
- [15:30] type: how-to
- [15:30] independence: tried-first
- [15:32] interaction: Korn's test failed (errors[:base] is empty). Explain attribute-specific errors.
- [15:32] type: bug
- [15:32] independence: tried-first
- [15:34] interaction: Korn's test passed after fixing error attribute. Successfully completed branch 05-comments.
- [15:34] type: how-to
- [15:34] independence: tried-first

### Branch Summary
- started: "14:20"
- finished: "15:35"
- completed: [✅]
- total_questions: [12]
- independence_score: [90%]
- understanding_score: [85%]
- curiosity_score: [5]
