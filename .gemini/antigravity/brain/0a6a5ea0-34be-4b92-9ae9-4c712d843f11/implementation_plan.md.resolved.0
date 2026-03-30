# Plan: Room Overflow & Capacity Splitting

Provide a brief description of the problem, any background context, and what the change accomplishes.
Currently, the Genetic Algorithm assigns exactly one Subject to exactly one Room. If the number of students taking the exam exceeds the room's capacity, the GA applies a "fitness penalty" but does **not** allocate a second room.

Furthermore, if we simply forced the GA to assign two rooms for one subject, the Hall Ticket generator would break. When a student prints their Hall Ticket, they would see both rooms listed for the same exam, because the system wouldn't know *which* specific student belongs to *which* room.

To make room overflow possible, we have to change the architectural design so that the system tracks exactly which chunk of students go to which room.

## Proposed Changes

### 1. Database Model Updates (`backend/src/models/TimetableRun.js`)
We need to track exactly who sits in which room so hall tickets are accurate.
- **[MODIFY]** `TimetableRun.js`: Add `allocatedStudents: [{ type: ObjectId, ref: 'Student' }]` to the `scheduleItemSchema`.

### 2. Timetable Generation Controller (`backend/src/controllers/runs.controller.js`)
We will change `startRun` so that the room allocation becomes a deterministic "bin-packing" algorithm that runs *after* the Genetic Algorithm figures out the clash-free timeslots.
- **[MODIFY]** `runs.controller.js`: 
  - When the GA finishes, group the subjects by their assigned timeslot.
  - Sort the students enrolled in each subject by **Roll Number**.
  - Distribute the students sequentially into the available rooms for that timeslot until all students are seated. Create a new `scheduleItem` for each room used.

### 3. Hall Ticket Generator (`backend/src/controllers/runs.controller.js`)
- **[MODIFY]** `runs.controller.js`: Update `generateHallTicket`. Instead of fetching all rooms assigned to the subject, fetch only the specific room where the student's `_id` is inside the `allocatedStudents` array.

### 4. Excel Export & UI (`backend/src/utils/excelGenerator.js`)
- **[MODIFY]** `excelGenerator.js`: Modify the export logic so that if a subject is split across multiple rooms, the Excel sheet renders them clearly (e.g. `CSE-101 (Subject X) - 60 Students`).

---

## User Review Required

> [!WARNING]
> This is a large architectural change affecting the core logic of the timetable generator and the database schema. After implementing this, any older timetable "Runs" already generated in the database might not work properly when downloading hall tickets because they won't have the new `allocatedStudents` tracking array.

## Open Questions

> [!TIP]
> Do you want the students split into rooms **Sorted by Roll Number** (so e.g. Roll 1 to 60 go to Room A, and Roll 61 to 100 go to Room B)? This is the standard way exams are held, but let me know if you prefer a different mechanism!

## Verification Plan
### Manual Verification
- We will start a new GA run.
- We will ensure a Subject has 150 students, but the max room capacity is 60.
- We will verify that three schedule items are created for that subject (60, 60, 30).
- We will download a hall ticket for a student in the overflow batch and verify the Hall Ticket specifies the correct overflow room.
