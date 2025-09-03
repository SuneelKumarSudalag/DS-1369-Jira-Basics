# Jira Basics - My Study Notes

## Table of Contents
- [What is Jira?](#what-is-jira)
- [The Jira Hierarchy](#the-jira-hierarchy)
- [Workflow Statuses](#workflow-statuses)
- [How Everything Works Together](#how-everything-works-together)

---

## What is Jira?

**Definition**: Jira is a project management and bug tracking tool that helps teams organize, assign, and track work from start to finish.

**Think of it as**: A digital workspace where you break down big projects into manageable pieces and monitor progress.

**Main Purpose**: Transform chaotic project work into an organized, trackable process.

---

## The Jira Hierarchy

### Think TV Series Structure
Just like a TV series has seasons → episodes → scenes, Jira has:

```
Epic → Story → Task → Sub-task
```

### Epic

- **What**: The biggest piece of work (like an entire TV season)
- **Size**: Large body of work spanning multiple sprints
- **Example**: "Build a Wishlist Feature" for an e-commerce website
- **Purpose**: Describes the overall project goal

### Story 

- **What**: Smaller pieces that make up an epic (like individual episodes)
- **Size**: Work completed within a single sprint
- **Example**: "Save product to wishlist" or "View saved wishlist"
- **Purpose**: Describes functionality from user's perspective

### Task

- **What**: Specific actionable work items
- **Size**: Individual work items contributing to a story
- **Example**: "Create wishlist button on product page"
- **Purpose**: Concrete work that needs to be done

### Sub-task

- **What**: Even smaller, detailed steps within a task
- **Size**: Smallest unit of trackable work
- **Example**: "Design button layout" or "Write database schema"
- **Purpose**: Break down tasks into daily actionable steps

---

## Workflow Statuses

Think of statuses as **train stations** - each issue travels through these stops:

### Backlog

- **Meaning**: Work that's planned but not yet started
- **Visual**: Issues waiting in line
- **Purpose**: Storage area for future work
- **Action**: Prioritize and plan when to start

### Work in Progress (WIP)

- **Meaning**: Work currently being actively done
- **Visual**: Issues being worked on right now
- **Purpose**: Shows team focus areas
- **Best Practice**: Limit WIP to avoid multitasking

### Ready for Review

- **Meaning**: Work complete but needs checking
- **Visual**: Items waiting for approval/testing
- **Purpose**: Quality control checkpoint
- **Urgency**: Should be reviewed quickly to maintain flow

### Blocked

- **Meaning**: Work that cannot continue due to obstacles
- **Visual**: Red flag indicating problems
- **Purpose**: Makes bottlenecks visible
- **Action**: Team should swarm to remove blockers

### Done

- **Meaning**: Work is completely finished and delivered
- **Visual**: Green status showing completion
- **Purpose**: Final destination for completed work
- **Resolution**: May include completion reason (finished, cancelled, duplicate)

---

## How Everything Works Together

### The Flow Process

1. **Start**: Create epic with big goal
2. **Break Down**: Divide epic into stories
3. **Detail**: Break stories into tasks/sub-tasks
4. **Plan**: Move items from backlog to active work
5. **Execute**: Work progresses through statuses
6. **Complete**: Items reach "Done" status

### Example Workflow Journey

**Normal Flow:**
```
Backlog → Work in Progress → Ready for Review → Done
```

**When Issues Arise:**
```
Work in Progress → Blocked → Work in Progress → Done
```

### Story Points & Estimates
- **Purpose**: Quantify work complexity/effort
- **Usage**: Help plan sprint capacity
- **Scale**: 1 (simple) to 8+ (complex)
- **Example**: Login feature = 3 points, Payment system = 8 points

---
