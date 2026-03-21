---
branch: 04-publish-rules
student: "Korn"
group: ""
date: "2026-03-21"
mode: "AI Mentor"
---

# Progress: 04-publish-rules

## Branch 04-publish-rules
### Checkpoint 1: Where Do Business Rules Live?
- Answered model correctly: [✅]
- Explained why: [✅]

### Checkpoint 2: Test-First Meaning
- Understood fail-first: [✅]

### Checkpoint 3: changed? vs published_changed?
- Explained difference: [✅]
- Understood combined logic: [✅]

### Challenge: Write Test
- Completed without hints: [✅]
- Hints used:
- Time:
- Test passes:

### Interaction Log
- [11:54] Korn switched to 04-publish-rules. Welcome him to the 'Business Rules' topic.
- [11:54] type: why
- [11:54] independence: tried-first
- [12:06] interaction: Korn hit a conflict generating post test. Explained that scaffold already created it and he can edit the existing one.
- [12:06] type: how-to
- [12:06] independence: tried-first
- [12:08] interaction: Korn added the tests. Instructed him to run them and explain why they fail.
- [12:08] type: why
- [12:08] independence: tried-first
- [13:25] interaction: Korn hit a Minitest 6 'wrong number of arguments' error. Suggested downgrading to Minitest ~> 5.0 in the Gemfile.
- [13:25] type: bug
- [13:25] independence: asked-directly
- [13:27] interaction: Korn hit a NotNullViolation in the test due to existing fixtures. Instructed him to clear test/fixtures/posts.yml.
- [13:27] type: bug
- [13:27] independence: tried-first
- [13:30] interaction: Korn hit a UniqueViolation error on User email in fixtures. Instructed him to also clear test/fixtures/users.yml.
- [13:30] type: bug
- [13:30] independence: tried-first
- [13:31] interaction: Korn hit 'User must exist' in the test. Instructed him to create a user and assign it to the post in his tests.
- [13:31] type: how-to
- [13:31] independence: asked-directly
- [13:32] interaction: Korn accidentally removed the class wrapper in post_test.rb. Explained that tests must be inside a class.
- [13:32] type: bug
- [13:32] independence: asked-directly
- [14:07] interaction: Korn fixed his tests, updated fixtures correctly, and implemented the validation. Tests are passing.
- [14:07] type: how-to
- [14:07] independence: tried-first
- [14:11] interaction: Explained that model protects data from all sources (Mobile, API, Terminal), not just the web controller. Asked about test-first.
- [14:11] type: why
- [14:11] independence: asked-directly
- [14:13] interaction: Korn correctly identified TDD (Red-Green-Refactor). Asked about published_was over current value.
- [14:13] type: why
- [14:13] independence: asked-directly
- [14:15] interaction: Explained that published_was (old value) allows the first publication but blocks subsequent edits. 04-publish-rules finished.
- [14:15] type: why
- [14:15] independence: tried-first

### Branch Summary
- started: "11:54"
- finished:
- completed:
- total_questions:
- independence_score:
- understanding_score:
- curiosity_score:
