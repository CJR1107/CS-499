# Corey Ralls

Computer Science Portfolio | SNHU | CS 499

This portfolio contains two projects from my computer science coursework and the three enhancements I completed for my capstone.

[Self-Assessment](#professional-self-assessment) · [Code Review](#code-review) · [Software Design](#software-design-and-engineering) · [Algorithms](#algorithms-and-data-structures) · [Databases](#databases)

## Professional Self-Assessment

Throughout my time at Southern New Hampshire University, I have gained knowledge and experience in several areas of computer science. When I first started the program, I was mainly interested in programming and learning how applications were created. As I completed more courses, I realized there was much more to computer science than just writing code. I learned how important planning, testing, security, and problem-solving are when developing software. Completing my degree and putting together this portfolio has allowed me to see how much I have improved since beginning the program. My goal after graduation is to pursue a career in information technology or software development and continue building my experience in the field.

One of the most important skills I developed throughout the program was communication. Participating in course discussions allowed me to see how other students approached problems differently. Receiving feedback from instructors also helped me recognize areas where my work could be improved. I learned that being able to explain why a decision was made is just as important as making the decision itself. In a professional environment, not everyone will have the same technical background. Being able to explain information clearly to coworkers, managers, and customers is something I believe will benefit me throughout my career.

In CS 250, I learned about working in a team environment through the Agile development process. This course helped me understand the different roles within a software development team and how each person contributes to the overall project. I learned how sprint planning, sharing feedback, and communicating progress can help a team stay organized and meet project requirements. One of my biggest takeaways was that teamwork requires accountability and a willingness to consider other people's ideas. I plan to apply these practices when working with development teams throughout my career.

My experience with data structures and algorithms helped me improve the way I approach programming. Earlier in the program, I was more concerned with getting my code to work than how efficiently it worked. Over time, I learned to consider how information is organized, accessed, and processed within an application. I also learned that there can be several ways to solve the same problem, but some approaches may be more practical than others. Understanding these differences has helped me become more confident when making programming decisions.

Software development has been one of my favorite areas of the computer science program. I enjoyed working on projects that allowed me to create applications with a practical purpose. One example outside of my portfolio is the Travlr Getaways website from CS 465. During this course, I worked with frontend and backend development, RESTful APIs, and MongoDB. This project helped me understand how different parts of a website communicate with each other.

I also gained experience working with relational and nonrelational databases throughout the program. Using SQL, SQLite, and MongoDB helped me understand different methods of storing and managing information. I learned that choosing a database depends on the needs of the application and how the information will be used. These experiences have given me a better understanding of how applications work beyond what the user sees on the screen.

Before beginning the computer science program, I did not fully understand how much security was involved in software development. Throughout my courses, I learned about authentication, input validation, protecting user information, and identifying potential weaknesses in software. An application can work as intended but still have security issues that put its users at risk. This is something I have learned to consider when developing or improving a project. Security is an area where I would like to continue expanding my knowledge as I begin my professional career.

The projects included in my portfolio represent the knowledge and skills I have gained throughout my degree. I selected artifacts that allowed me to demonstrate my abilities in software design and engineering, algorithms and data structures, and databases. My Warehouse Inventory application demonstrates my experience with mobile application development and managing inventory information. Working on the enhancements allowed me to revisit previous code and identify areas that could be improved. My database enhancement also gave me the opportunity to apply what I learned about storing, retrieving, and managing information. The code review included in my portfolio explains the original functionality of my projects and the improvements I planned to make. Each narrative discusses the enhancement process, the skills I demonstrated, and what I learned from completing the work. Together, these artifacts show my progress throughout the computer science program.

Overall, completing my degree at Southern New Hampshire University has helped prepare me for a career in technology. I know there is still a lot for me to learn, especially as technology continues to change. However, I feel that the experience I have gained throughout this program has provided me with a solid foundation to begin my career. I look forward to applying my knowledge in a professional environment, gaining real-world experience, and continuing to improve my skills.

[Download self-assessment (Word)](Self%20Assessment.docx)

---

## Code Review

In this video, I walk through my original projects and explain the changes I planned to make for the capstone.

[Watch the CS 499 Code Review Video](https://youtu.be/UBtjuw7_9fE)

---

## Software Design and Engineering

### Inventory Management App (CS 360)

**Tools:** Java, Android Studio, SQLite

For this milestone, I selected the Auto Inventory app I developed in CS 360 in 2026. The project is an Android application intended to help a small shop keep track of supplies such as oil filters and other parts. I chose it because it represents my experience with Java, Android Studio, screen layouts, and basic application navigation. The original version had screens for adding and viewing items, but some features were only demonstrations. For example, the inventory list had fixed sample entries, and saving an item did not keep the information. I wanted to improve the app so those screens actually worked together.

My enhancement focused on the goals in my Module One plan: better code organization, fewer errors, and easier navigation. I added a separate SQLite database helper so inventory data is managed outside the screen code. Users can now add, edit, and delete items, and their changes are saved locally. I also added checks for missing names and invalid quantities, plus a confirmation before deleting an item. A low-stock report makes it easier to see which supplies need attention. The original screen included login buttons that did not verify an account, so I replaced them with an honest entry screen for a local demo. I removed the unused text-message permission as well. These changes show progress toward the software engineering outcome by making the program more useful and easier to maintain. They also support the security outcome by reducing unnecessary permissions and avoiding a misleading login screen. I am keeping the more detailed searching, sorting, and performance work for my algorithms and data structures enhancement, as planned.

Working on this artifact helped me understand how much difference code structure makes when a project grows. Moving storage and validation into their own classes makes it easier to follow what each screen does and fix problems without changing unrelated parts. The main challenge was changing a mostly static interface into one that handles real data and updates correctly after users make changes. I added basic validation tests and prepared a manual test checklist for Android Studio. The full Android build and emulator behavior have not yet been verified. This is a good example of how I have improved my approach to planning, testing, and maintaining software since the original project.

[Original source code](CS%20360%20Original%20Project.zip) · [Enhanced source code](Milestone%20%232.zip) · [Narrative (Word)](Milestone%20%232.docx)

---

## Algorithms and Data Structures

### Inventory Search and Sorting (CS 360)

**Tools:** Java, Android Studio, SQLite

For this milestone, I used my inventory management app from CS-360 Mobile Architect and Programming. I created the Android app during my earlier coursework to let users add inventory items, update quantities, edit records, and delete items. The app saves its data in a local SQLite database. I wanted to build on this project because it gave me a working app where improvements to searching and sorting would be easy to see.

I chose this app because managing inventory depends on finding and organizing records. Before the enhancement, the inventory screen displayed items in name order but did not offer search or different sorting options. I added a search field and a menu for sorting by name or quantity. I also moved the searching and sorting code into a separate InventoryAlgorithms class so it is easier to understand and test. These changes show how algorithms and data structures can improve a feature that people use in a real application.

The new search uses a binary search to locate the starting position for names that match the beginning of the search text. It then collects the matching items. I made the search case-insensitive and allowed extra spaces around the search text. The sorting feature supports A-to-Z, Z-to-A, lowest quantity first, and highest quantity first. The program uses a list of inventory records and a comparator for the chosen order. These changes support the course outcome of designing and evaluating computing solutions using algorithms and appropriate trade-offs. They also support software engineering practices because I separated the algorithm code from the user interface.

This enhancement helped me understand why it matters how data is organized before searching it. Binary search only works correctly when the records are in the expected order, so I made sure the search uses a list sorted by name before applying the search. I also had to decide how to handle items with the same quantity and what should happen when a search has no results. Using the item name as a tie-breaker makes the results more predictable. I added unit tests for ordering, missing results, blank searches, and case-insensitive matches. The main challenge was adding new features without changing the app’s existing inventory controls. The full Android interface and device interactions still need to be tested.

The original source is included alongside the enhanced Android Studio project in the submitted ZIP. Eight standalone Java algorithm checks passed. The Android Studio build and on-device behavior were not verified in this environment. Android Studio unit tests are included to run in the project.

[Original source code](CS%20360%20Original%20Project.zip) · [Enhanced source code](Milestone%20%233.zip) · [Narrative (Word)](Milestone%20%233.docx)

---

## Databases

### Grazioso Salvare Animal Rescue Dashboard (CS 340)

**Tools:** Python, MongoDB

My database project is the animal rescue dashboard I originally made in CS 340 in October 2026. It uses Python and MongoDB to find shelter dogs that could qualify for rescue training. Users can choose a rescue type and see the matching dogs in a table, chart, and map.

I picked this project because the dashboard depends on getting the right information from the database. In my Module One plan, I wanted to improve searching, validation, security, and the way records are displayed. The updated project builds its queries in a separate Python file and only requests the fields the dashboard needs. There is also a script to create an index using animal type, sex, breed, and age. The original rescue categories and layout are still in place.

Another change is how the program handles passwords and bad input. The password is supplied when the program runs rather than stored in the code. The program rejects unknown rescue categories and prevents update or delete requests with empty filters. Missing information and incorrect map coordinates are handled before displaying the records. A database error also produces a different message than a search with no matches.

The changes support my original goals for database development and security. They also relate to evaluating computing solutions. For example, adding an index takes extra storage but may help MongoDB find records faster. Live MongoDB testing and query performance measurements are still outstanding.

One important lesson from this project is that a working search feature is not necessarily a secure or efficient one. The challenge in this enhancement is keeping the original rescue filters accurate while limiting what the dashboard can request from the database. Incomplete animal records also need to be handled so they do not cause problems with the map or table. The index is intended to help with searches, but its actual effect needs to be measured.

All 11 local tests passed. They cover the rescue filters, invalid input, selected database fields, index definition, and record cleanup. The Python and notebook code passed syntax checks as well. Live MongoDB performance and the dashboard in a browser have not been verified. The ZIP includes instructions for checking those features in Codio.

[Original source code](CS%20340%20Original%20Project.zip) · [Enhanced source code](Milestone%20%234.zip) · [Narrative (Word)](Milestone%20%234.docx)

---

## Additional coursework files

- [CS 360 original project documentation](CS%20360%20Original%20Project.docx)
- [CS 340 original project documentation](CS%20340%20Original%20Project.docx)
- [CS 360 additional enhancement archive](CS360%20Project%20Enhancement.zip)

## Acknowledgment

ChatGPT (OpenAI) assisted with drafting and revising the professional self-assessment and organizing this portfolio.
