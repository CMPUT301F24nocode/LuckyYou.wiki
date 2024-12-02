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

## Sprint Planning and Reviews

### Work Completed in Sprint
1. Worked on rest of the **EntrantList** (Selected List, Cancelled List, and Attendee List) - Fuad and Rik  
2. Completed rest of the **User part of the user stories** - Prabhjot  
3. Developed and tested **Notifications** - Rik  
4. Implemented functionality for **Uploading and updating event posters** - Kanishk  
5. Integrated **SwipeRefreshLayout** into necessary classes - Fuad  
6. Fixed multiple bugs across modules - Fuad, Rik, Kanishk, Prabhjot  

### Issues
- Sprint plans are cursory or absent.  
- Demo preparation was insufficient, with only 14 stories successfully demonstrated.

### Actions
- Develop detailed sprint plans and review them regularly.  
- Include the completed work in the next sprint retrospective for acknowledgment and validation.  
- Rehearse demos to ensure smooth and comprehensive presentations.

---

## Bug Fixes
- Fixed bugs in various modules: Fuad, Rik, Kanishk, Prabhjot, and Kaustav  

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
