## Daily command (version 0.3.2 and up)

Get notes from previous work day, to be used during daily standup.
Will return time entries from the day before, except on Monday, which will return entries from last Friday.

```
> harvest daily

- Some task note.
- Another task note.
- Yet another task note.
```

## List command (version 0.3.2 and up)

Get time entries from the current day (by default) or another day.

```
> harvest list

(3.5 hours) - Big project
Programming - Some task note.

(2.0 hours) - Another project
Project Management - Another task note.

(2.5 hours) - Another project
Programming - Yet another task note.
```

```
> harvest list --day 2019-01-02

(8.0 hours) - Old project
Programming - Finish project.
```

## Log command (version 0.3.2 and up)

Log entry for the current day, using [FZF](https://github.com/junegunn/fzf)

```
> harvest log

Choose Harvest Project:  
3/3
> Big project
Another project
Old project

(ENTER)

Choose Project Task: 
2/2
> Programming
Project Management

(ENTER)

Amount of Hours to log?:
16/16
> 0.5
1.0
1.5
(...)
8.0

(ENTER)

(Optional) Add task notes? Press enter to leave blank: <enter note>

(ENTER)
```