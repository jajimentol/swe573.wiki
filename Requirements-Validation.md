# Scenarios

## Scenario 1
- **An active user**, who uses the application weekly, **_wants to search for scientific documents_** on a specific subject, **"muscle fatigues"**.
- **The user** is a registered user, **automatically logs in** when the application is opened.
- The user enters the string **"muscle fatiges"**, which **includes a _typo_**, to the search field.
- Search results include some documents related to "muscles", and advices **"did you mean _muscle fatigues_?"** at the top.
- The user **realizes that there is a typo**, and **searches again with the corrected string**.
- **"Muscle fatigues" realted search results are presented to the user.**
- The user **selects** a few of the documents, and _starts gathering information._

Persona: An active user, who searches for documents
Preconditions: Registered user, knows how to search, have experience within the application
Actions to achieve the desired goal:
* case authentication
* case search(with keywords)
* case typo(includes an advice)
* case results(find correct documents related to keywords)
* case select(routes to document details)
Acceptance criteria: User reaches select case