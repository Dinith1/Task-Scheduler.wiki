# Design Decisions

## Reading Input File

## Output File

## Node and Edge Classes
- Created these objects to represent tasks to be scheduled
- Didn't include start and end times for nodes as the Processor concerns these

## Greedy Algorithm
- Used a greedy algorithm as Milestone 1 required a valid schedule, not an optimal schedule
- Easier to conceptually understand while solidifying our understanding of parallelisation

## Dependencies
- Taking into consideration if the input file was unordered

## Scheduling onto Processors
- Implemented using a Greedy Algorithm
- Algorithm schedules nodes onto each processor according to the finishing times of the processors
- Scheduling also takes into account the communication links when calculating the cost in the Processor class 

## Command Line

# Development Findings

## Code Quality
- Including coding standards, comments, documentation, testing
- When writing methods, write Javadoc comments about the method to ensure other team members have clear understanding of code
- Ideally, want self commenting code but use in-line commenting where some areas are unclear (don't want redundant comments)
- Testing was done on a variety of machines across the team: Windows and Linux

## Project Management Performance
- Difficult to keep track of messages/status of tasks in Facebook Messenger
- Aiming to utilise Github Project Board more to keep track of bugs and PRs

- Accidentally taking over other's tasks and scope creeping due to lack of clear definitions of tasks and expectations
- Aiming to improve clear communication by updating Issues and Project Board more frequently

## Compliance with Waterfall Model Development Process
- Our feedback for our Project Plan was we did not include an essential part of the Waterfall Model: Design phase
- This was left out by mistake, however, we created a detailed design of our objects and algorithm before implementing
- With this development process, we were inclined to make tests beforehand (based on the best practice of TDD) 

## Github
- Difficulty adjusting to using Github as a central portal for software development tools e.g. Using the Issues tracker, Project Board to update team members about new bugs and tasks to be done

## Unexpected Findings

