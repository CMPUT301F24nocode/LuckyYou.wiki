# Halfway Checkpoint Review - Summary

---

## Takeaways

- **Attendees**: Kaustav, Rik, Prabhjot, Kanishk, Fuad, Aryan  
- **Absent**: None  
- **Purpose**: Review halfway checkpoint progress, address challenges, incorporate TA feedback, and align project goals for submission.

---

## Feedback and Action Items

### Codebase
- **Completed User Stories**:  
  - ~18 user stories implemented; several have unresolved bugs.  
  - Additional work completed:  
    - **EntrantList** (Selected List, Cancelled List, and Attendee List) - Fuad and Rik  
    - Rest of the **User part of the user stories** - Prabhjot  
    - **Notifications** implementation - Rik  
    - **Uploading and updating event poster** - Kanishk  
    - **SwipeRefreshLayout** added to necessary classes - Fuad  
- **Issues**:  
  - `FirstFragment` and `SecondFragment` are hard to read.  
  - Some classes lack controllers while others use them.  
  - Missing constraints and error checks.  
- **Actions**:  
  - Refactor `FirstFragment` and `SecondFragment` for readability.  
  - Standardize the use of controllers across the application.  
  - Add validation checks to improve robustness.

### Documentation
- **Current Status**:  
  - Model classes and methods are well-documented.  
  - Missing documentation in View classes.  
- **Actions**:  
  - Improve View class documentation for consistency.

### Test Cases
- **Issues**:  
  - Few test cases for the model layer; none for user stories.  
  - Tests incorrectly placed in `androidTest` (UI tests) and `test` (unit tests).  
- **Actions**:  
  - Relocate test cases to the appropriate directories.  
  - Add unit tests for critical functionalities and user stories.

### Diagrams
- **Issues**:  
  - Diagram is incomplete and unreadable due to upload issues.  
- **Actions**:  
  - Redraw the diagram with proper layering and upload in a readable format.

### OO Design
- **Issues**:  
  - Lack of clear role distinction in the design.  
  - Missing layering in the architecture.  
- **Actions**:  
  - Redesign architecture to include role-based separation and layering.

---

## Sprint Planning

### Detailed Work Completed in Sprint

1. **Entrant List Enhancements**:  
   - Developed features for **Selected List, Cancelled List, and Attendee List** to manage participants.  
   - Led by Fuad and Rik, including edge case handling and basic UI updates.  

2. **Completion of User Stories**:  
   - Finalized remaining functionalities related to the **User role**, focusing on profile updates and interaction features.  
   - Completed by Prabhjot with minor bug fixes and testing.  

3. **Notifications Implementation**:  
   - Designed and implemented notification delivery for user interactions and updates.  
   - Developed and tested by Rik, ensuring seamless integration across the application.  

4. **Event Poster Management**:  
   - Added functionality to allow users to upload and update event posters.  
   - Implemented by Kanishk with an emphasis on file handling and UI responsiveness.  

5. **SwipeRefreshLayout Integration**:  
   - Added swipe-to-refresh functionality for relevant pages to improve user experience.  
   - Completed by Fuad, covering activity lifecycle interactions and UI refresh states.  

6. **Bug Fixes Across Modules**:  
   - Addressed several critical and minor bugs identified during user story testing.  
   - Contributions made by Fuad, Rik, Kanishk, Prabhjot, and Kaustav, ensuring smoother functionality.  

### Sprint Issues
- **Planning**: Sprint plans were cursory, lacking clarity on individual responsibilities and timelines.  
- **Demo Preparation**: The previous demo was insufficiently rehearsed, resulting in only 14 stories being successfully demonstrated.  

### Actions
1. **Sprint Planning Improvement**:  
   - Develop detailed sprint plans in advance, allocating specific tasks and timelines to each member.  
   - Use the backlog to prioritize stories and coordinate progress updates during daily standups.  

2. **Demo Preparation**:  
   - Conduct thorough rehearsal sessions to ensure a seamless demo.  
   - Assign roles for the demo, such as narrators, demonstrators, and troubleshooters.  

3. **Backlog Refinement**:  
   - Incorporate all completed tasks (e.g., Entrant List, Notifications, SwipeRefreshLayout) into the backlog with proper tagging.  
   - Regularly update the backlog to track new tasks, in-progress items, and completed work.

---

## Key Actions Before Final Submission

1. Fix existing bugs and ensure all user stories are functional and tested.  
2. Implement constraints, validation, and error handling.  
3. Improve documentation and refine diagrams for better clarity.  
4. Complete lottery algorithm testing for edge cases.  
5. Prepare and rehearse the demo with clear role assignments.

---

## Conclusion

The team is progressing well but must address TA feedback and improve organization to meet final deliverable expectations. The focus for the next phase is on bug resolution, user story completion, documentation, and demo preparation.
