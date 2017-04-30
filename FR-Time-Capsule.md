**Time capsule** allows preservation of student submissions as they exist at deadline. Thus time capsule gives a hard guarantee to the instructor on the sanctity of the submitted code base.

Time capsule requires collection of student repositories at deadline. The subtle choices involved in this feature are:

1. **User List:** Obtaining the list of users
1. **Trigger event:** for collecting code from gitlab repositories

### User List ###
We can ask the instructor to provide users list for the whole course or for one assignment. Since each Autolab instance is tailored to a course, we can assume that each Autolab would have enrolled users list. We can store the list of enrolled users in a dedicated DB table. If such a list is available, we must utilize the same. Allowing the instructor to provide the list of users seems to be most generic and most useful. Code written for letting instructor submit a list of users can be utilized in other scenarios as well. We can reuse the list submission code in revaluation, make up, implementing closed system.
    Otherwise, we can proceed with the list of users who already got evaluated once in the chosen lab. Starting with the already evaluated user list seems easier and should be implemented first. For the sake of ease of progress, we must clearly separate the code that obtains the list of users (from DB table / instructor) and the code that takes an array and does the time capsule work.


### Trigger Event ###
We can perform time capsuling work when:

1. Student receives highest result evaluation
    
1. Student submits evaluation request
1. On evaluation deadline
1. On demand
