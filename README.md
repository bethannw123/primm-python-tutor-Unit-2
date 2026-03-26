
PRIMM Python Tutor
An interactive, research-based Python programming tutor for high school students
Built for: Grades 11–12 Introduction to Programming with Python
Aligned to: Georgia Standards of Excellence (GSE) for Computer Science 9–12
Developer: Charles R. Drew Charter Senior Academy — Engineering & Technology Department

What is this?
PRIMM Python Tutor is a mobile-friendly, browser-based interactive learning app that teaches Python programming concepts using the PRIMM pedagogical framework — a research-based approach developed at King's College London specifically for novice programmers.
Rather than asking students to write code from scratch before they understand it, PRIMM builds comprehension progressively: students first predict what code will do, then run it, then investigate how it works, then modify it, and finally make their own version. This sequence reduces cognitive load, builds accurate mental models, and increases confidence before independent creation.

The PRIMM Framework
PhaseWhat the student doesPredictReads a code snippet and predicts the output before running itRunSteps through the code in a simulated IDE shell and observes real outputInvestigateAnswers targeted questions to understand how and why the code worksModifySelects the correct modification to existing code to produce a new resultMakeChooses the correct original code solution from options, written from scratch

The full PRIMM sequence runs on the first problem of each concept. Subsequent problems enter mid-framework (at Investigate or Modify), since the student has already been introduced to the concept and doesn't need the full cold-start sequence again.


When a Student Gets Something Wrong
Getting an answer wrong does not stop progress. The app:

Highlights the correct answer in green so the student can see it immediately
Shows a targeted explanation of why their choice was incorrect
Presents a Similar Example — a structurally identical problem with different variables — that the student must answer correctly to move forward

This ensures students never advance past a concept they haven't demonstrated understanding of, while avoiding dead ends that stall learning.

Features

Adaptive flow — Each concept includes 2–3 progressively challenging problems. The first problem uses the full PRIMM sequence; later problems start at Investigate or Modify to avoid unnecessary repetition.
IDE-style shell — The Run phase simulates stepping through code line by line, with live execution commentary, green output, and red error messages — mirroring what students would see in a real development environment.
Error examples — Some Run phases intentionally produce errors (e.g., TypeError) so students learn to read and interpret Python error messages before they encounter them in the wild.
Badge system — Students earn named badges upon mastering each concept, providing visible recognition of progress.
Similar examples — Wrong answers trigger a parallel problem on the same concept, keeping students in productive struggle rather than stuck or skipping ahead.
Mobile-friendly — Designed for phone screens first; works on any device without installation.


Curriculum Coverage — Unit 2: Variables & Data Types
This initial release covers Unit 2 of the Introduction to Programming with Python course:
Concept 1 — Creating and printing variables

Assigning values using the = operator
Printing variable values with print()
Understanding that variable names and string quotes are not printed

Concept 2 — Data types and type errors

The four core data types: int, float, str, bool
Why arithmetic on strings causes a TypeError
Type conversion using int(), float(), and str()

Concept 3 — Naming conventions

Python's snake_case convention (PEP 8)
Rules for valid variable names: no spaces, no hyphens, no leading digits
Combining strings with concatenation and f-strings


Georgia Standards of Excellence Alignment
StandardDescriptionCS10-AP-1Create clearly named variables that represent different data types and collections of dataCS10-AP-2Use data types appropriately when solving computational problemsCS10-AP-3Develop programs that clearly communicate results to users

Research Foundation
This tool is grounded in the following research-based principles:

PRIMM Framework — Sentance, S., Waite, J., & Kallia, M. (2019). Teaching computer programming with PRIMM: a sociocultural perspective. Computer Science Education, 29(2–3), 136–176.
Cognitive Load Theory — Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. Cognitive Science, 12(2), 257–285.
Worked Examples Effect — Students learn more effectively when they study worked examples before attempting to solve problems independently.
Productive Failure — Wrong answers are learning opportunities. The Similar Example mechanism ensures students engage with the concept again rather than simply moving past it.


Technology

Built with React 18 (via CDN — no build tools or npm required)
Runs entirely in the browser — no server, no database, no login
Hosted via GitHub Pages — free, permanent, shareable link


Planned Future Units

Unit 3 — Input & Output (print(), input(), f-strings)
Unit 4 — Operators & Expressions
Unit 5 — Conditionals
Unit 6 — Loops
Unit 7 — Functions
Unit 8 — Lists & Iteration
Unit 9 — Dictionaries
Unit 10 — String Manipulation
Unit 11 — File Handling
Unit 12 — Error Handling
Unit 13 — Libraries
Unit 14 — Final Project Prep


License
This project was developed for educational use at Charles R. Drew Charter Senior Academy. Teachers and educators are welcome to adapt and use this tool for non-commercial classroom purposes with attribution.

Developed using Claude (Anthropic) as an AI-assisted design and development tool. All curriculum content, pedagogical decisions, and educational framing by the Drew Charter Engineering & Technology Department.
