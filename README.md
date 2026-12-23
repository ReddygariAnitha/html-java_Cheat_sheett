# java-sql-cheatsheet

A multi-page Java, Spring Boot and SQL interview cheat sheet written in plain HTML5. No CSS, no JavaScript, no frameworks.

## Pages

| File | Topic |
|------|-------|
| `index.html` | Home, how to use, links to all pages |
| `pages/core-java.html` | JDK/JRE/JVM, data types, String, ==, static, final, pass by value |
| `pages/oop.html` | Four pillars, overloading vs overriding, abstract class vs interface, constructors, this/super |
| `pages/collections.html` | List/Set/Map, ArrayList vs LinkedList, Map comparison, HashMap internals, fail-fast |
| `pages/exceptions-threads.html` | Checked vs unchecked, try/catch/finally, threads, synchronized, Runnable vs Thread |
| `pages/spring-boot.html` | Spring Boot, IoC/DI, annotations, layers, REST verbs |
| `pages/sql.html` | DDL/DML/DCL, constraints, joins, GROUP BY/HAVING, subqueries, indexes, normalization |
| `pages/interview-qa.html` | 30 questions with hidden answers |

## Run it

Open `index.html` in any browser (double-click it). No build step or server is needed.

## Folder structure

```
java-sql-cheatsheet/
  index.html
  pages/
  README.md
  .gitignore
```

## Notes

- Java and SQL examples were checked: the SQL results were run against a real database, and the HashMap example values were calculated.
- Spring Boot code is a reading sketch; it needs a Spring Boot project to run.
- Verify version-specific details in the official documentation (Java SE docs, Java Language Specification, Spring Boot reference, your database manual).

## Ideas for later

- Add a stylesheet (`css/style.css`) and link it from every page.
- Add a search box with a little JavaScript.
- Add a DSA notes page and link it in the navigation of every page.
