# TaskFlow

A campus task board where students post errands, others accept them, and payment in campus credits is held until the work is verified. The same app is built twice, in PHP and in Java servlets.

## Features

- **Priority feed:** tasks are ranked by category, reward and deadline with a priority queue
- **Escrow:** the reward is locked when a task is posted, and helpers put down a stake when they accept
- **Verify and pay:** credits are released once the poster confirms the work
- **Tasker levels** based on XP, with a leaderboard and a credit history
- **JSON endpoint** for ranked tasks in the Java version
- Four colour themes

The ranking formula:

```text
score = category weight × 10 + reward × 0.5 + deadline bonus
```

## Tech stack

PHP (PDO), Java servlets and JDBC, SQLite, HTML, CSS, JavaScript

## Project structure

```text
php/              PHP version
java-servlets/    Java version, with an embedded server
assets/           shared CSS and JavaScript
lib/              servlet API and SQLite JDBC jars
```

## How to run

**PHP**

```bash
cd php
php -S localhost:8000
```

**Java**, from the repo root:

```bash
javac -d java-servlets/bin -cp "lib/*" $(find java-servlets/src -name "*.java")
java -cp "java-servlets/bin:lib/*" com.campity.server.EmbeddedServer    # http://localhost:8080
```

On Windows, use `;` instead of `:` in the class path, and run the `javac` line in Git Bash.

## Notes

- **Coursework:** a Web Technologies project that re-creates an earlier app called Campity. Some class names still use its "quest" wording.
- Use a separate database for each version. They hash passwords differently, and the Java login does not properly check accounts created in PHP.
- The report files and scripts in the root are coursework documents.
