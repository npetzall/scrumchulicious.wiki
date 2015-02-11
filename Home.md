## Welcome to the scrumchulicious wiki!

### Requirement/Features
1. A sprint duration can be at most 1 calendar month
1. First day of sprint is allocated to sprint planning(8 hours).
1. Last day of sprint is allocated to sprint review(4 hours) and reflection(4 hours).
1. During last day of sprint the sprint is locked down. Unfinished items will be copied back to Backlog. 
1. To finalize the sprint during the review you need to comment unfinished tasks, any tasks that has estimate/work differance and comment any difference between resource and work hours.
1. When starting sprint planning resources are selected for the sprint and their commitment to the sprint in percentage allocated 100% or 50%.
1. Available hours in a sprint are calculated in relation to previous sprint. As an example:
1. Previous sprint was estimated to 800 hours, allocated resources were 900 hours and resources only used 700 hours and there was 150 estimated hours left on unfinished tasks. With the same team the new sprint will have 650 available hours. (This is an example, the calculation would actually take 3 variables, which are estimate difference (800 - 700 - 150), resource commitment difference(900-700) and previous sprint hours. Algorithm is not yet written.
1. Resource hours have a deductions for Daily Scrum and for Sprint planning. So 40 hours a week for 4 weeks with a 100% commitment will be 160 hours and will be deducted 8 hours planning and 5 hours for daily scrum. So actual resource hours are 147 hours.
1. There will be tasks added automatically for review(4 hours * Dev team size) and reflection(4 hours * Dev team size) they will always be bound to the bottom of the sprint task list.
1. You can never add more estimate hours than available during initial planning. During the sprint if the estimates and the work hours shows that there is room you’ll be able to add tasks.
1. When all available hours has been used or the task selection and refinement is done. A sprint goals is written and tasks related to that goal are highlighted.
1. Backend will communicate with rest and websocket. So the frontend can developed as native clients as well as webapps.
1. Task will be able to group in multiple levels of taskholders the leafs will be tasks. This so that a function can be a taskholder, taskholder for server/client and then tasks to perform. This to simplify the progress monitoring of functions/features.
1. A task can have dependencies to other tasks as such the binding is bidirectional so that when a task is 90% complete the depending task assignee can be informed.
1. The task description is versioned.
1. A task can contain comments.
1. An overview will exists which will list available tasks, progress on sprint goal and graph showing: burn-up/down, difference between estimate and work, difference between available hours and remaining estimate.
1. Start page for a product will show a warning when you fall behind (X hours behind, default 8 hours).
1. System will only count workdays, except if work has been done on a weekend or holiday so to not start monday with a warning because nobody worked the weekend.
1. Web/mobile-app to use during estimates. (Show task and a selection between ½ hour to ?. After all participants have answered everybody will see the average and min/max estimate.
1. System will be role base, and will use the scrum roles. Each role will have specific views. All users will have read but only the role bound to that view will have write.
1. A user can have at most two roles.
1. Possibility at the end of a sprint connect it to a build artifact.
1. Possibility to connect tasks to 3rd party systems (QC, Perforce, Github etc etc) 
1. Task will contain a field for type which will allow filtering and also mapping to definition of done criterias.
1. System will contain one definition of done, but using a filters some criterias can be excluded as not applicable, filters are applied to Task.type field.



