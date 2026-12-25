# Exam builder (WinForms + SQL Server)

A C# desktop app from late 2022 for creating exams: set a theme and date, then add, edit and delete questions. Questions are either open or multiple choice (QCM), and everything is saved to SQL Server.

The screens follow a state diagram drawn before the code:

![State diagram of the form](Conception/Capture.PNG)

**Practised here:** inheritance (`Question` → `QuestionOuverte`, `QuestionQcm`), state-driven UI, ADO.NET with parameterized queries.

| File | Role |
|---|---|
| [`Form1.cs`](ExamenForm/Form1.cs) | The form and its states |
| [`Examen.cs`](ExamenForm/Examen.cs) | An exam and its list of questions |
| [`Question.cs`](ExamenForm/Question.cs) | Abstract base class for both question types |
| [`mdb.cs`](ExamenForm/mdb.cs) | Database access |

## Requirements

Windows, .NET 6, and a local SQL Server database named `Exams` with the tables `Exam`, `Question` and `Proposition`. The script that creates the tables is not included.

> Coursework, kept as it was written and not maintained. The class design started in [Tp2-Examen](https://github.com/OuadieZerhouni/Tp2-Examen).
