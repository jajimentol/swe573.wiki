# Scenarios

## Scenario 1 - Searching with typo
- **An active user**, who uses the application weekly, **_wants to search for scientific documents_** on a specific subject, **"muscle fatigues"**.
- **The user** is a registered user, **automatically logs in** when the application is opened.
- The user enters the string **"muscle fatiges"**, which **includes a _typo_**, to the search field.
- Search results include some documents related to "muscle", and advices **"did you mean _muscle fatigues_?"** at the top.
- The user **realizes that there is a typo**, and **searches again with the corrected string**.
- **"Muscle fatigues" realted search results are presented to the user.**
- The user **selects** a few of the documents, and **_starts gathering information_**.
***
* Persona: An active user, who searches for documents
* Preconditions: Registered user, knows how to search, have experience within the application
* Actions to achieve the desired goal:
1. case authentication
2. case search(with keywords)
3. case typo(includes an advice)
4. case results(find results related to keywords)
5. case select(routes to document details)
* Acceptance criteria: User reaches select case, by using advice

## Scenario 2 - Document labeling with a tag

- A **newly registered used**, wants to **try out the tag labeling** feature of the application.
- The user **searches** for the string "_muscle fiber structure_".
- Search **results are presented** to the user.
- The user **selects a document** from the results.
- Application **routes** the user to the document info.
- The user identifies keyword "_myofibril_"
- The user **decides to tag** the document with "_myofibril_"
- The user gets the URL link from Wikidata. 
- The user **uses the "Add Tag" feature**.
- The user **saves** the tag and the link.
- The user **searches** for the string "_muscle fiber structure_" again, **to see if the tag is saved and highlighted**.
***
* Persona: A newly registered user, wants to try tag labeling
* Preconditions: Registered user, no experience within the application
* Actions to achieve the desired goal:
1. case authentication
2. case search(with keywords)
3. case results(find results related to keywords)
4. case select(routes to document details)
5. case tagging(enters a string for tag)
6. case search(searches again)
7. case results(find results related to keywords, with updated tags)
* Acceptance criteria: The document shall be updated with tag in results screen

## Scenario 3 - Search for previously tagged documents

- An **active user**, who **tagged some documents before**, wants to **search for the tag itself** to access to the documents
- The user **enters the search screen**.
- Previously **used tags are automatically ordered horizontally** below the search bar.
- The user **selects a tag** from the list.
- The **search results with the labeled tag are presented**.
***
* Persona: An active user, wants to search for used tags
* Preconditions: Registered user, have experience within the application, used tagging feature before
* Actions to achieve the desired goal:
1. case authentication
2. case tagSearch(from previously used tag list)
3. case results(find results with tags)
* Acceptance criteria: The user shall see the documents with searched tag

Task: Create 3 user scenarios
Duration: 3 hours
Type of work: Study, analyze and report