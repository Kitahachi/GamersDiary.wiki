# Domain Model Concept
![domainmodel](https://github.com/user-attachments/assets/ff3196cc-41fb-4406-88dc-9291f2a03bb0)

# Domain Model Classes
### Gamer
A registered user of A Gamer’s Diary who writes, reads, and manages diary entries about games.

### Game
A video game title that diaries can be associated with.

### DiaryEntry
A personal log written by a Gamer, capturing thoughts, emotions, progress, media attachments.

### MediaAttachment
An optional image, video, or audio file added to a DiaryEntry.

### Comment
A piece of feedback or discussion posted by a Gamer on another user’s public DiaryEntry.

### Bookmark
A record created by a Gamer to save a specific DiaryEntry for easy future access.

### ReadLog
An association-class instance created each time a Gamer reads a published DiaryEntry, recording information about when the read occurred.