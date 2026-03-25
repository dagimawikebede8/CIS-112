# CIS-112
A repository for everything done in the lab of CIS122 in John Burke's class
# University Course Registration System

A Java data structures project for a university-level CIS assignment.

## Problem
Build a course registration system that manages:
- students
- courses
- enrollment
- waitlists

## Data Structures Used
- `HashMap` for storing students and courses by ID
- `HashSet` for enrolled students
- `LinkedList` as a queue for waitlisted students

## Features
- Add students
- Add courses
- Enroll students
- Waitlist handling
- Drop students
- Auto-promote from waitlist

## How to Run

Compile:

```bash
javac src/cis/registration/model/*.java src/cis/registration/service/*.java src/cis/registration/Main.java
