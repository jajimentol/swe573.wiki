# Project Description
Scientific documents embody knowledge across time, disciplines, and regions. Authors refer to the same concepts with alternative terminology and have different styles of writing. It is important to be able to extract information from repositories of documents to aggregate and search information from various perspectives. This project concerns extracting information from scientific documents in Medical Domain. These documents will be processed to identify domain- specific concepts such as those that relate to anatomy, disease, and patients.
The project will enable users to search and tag scientific documents from PubMed.

# Glossary
* Admin: The master user, that can see, control and moderate everything.
* User: A single person that uses the application and takes actions.
* Activity: Every action that is made by users or admin.
* Document: A single scientific article that includes an author, abstract, date and a publisher.
* Entrez: A search engine, that allows users to search many discrete health sciences databases.
* PubMed: A free resource supporting the search and retrieval of biomedical and life sciences literature with the aim of improving health, both globally and personally.
* Activity Stream 2.0: A JSON syntax for describing Activity
* Swagger: An interface description language for describing RESTful APIs expressed using JSON.
* 7/24: 7 days a week / 24 hours a day.

# Functional Requirements
## User Requirements
### Registration/Login Requirements
1. Users shall be able to register with a valid e-mail.
2. Password of a user shall contain only alphanumeric characters.
3. Password of a user shall be at least 8 characters length.
4. Registered users shall automatically login to application.
5. Users shall verify the email they use for registration.

### Search Requirements
1. Users shall be able to search documents from PubMed.
2. Users shall get typo correction advices while searching.
3. An empty state shall be presented if no search results are available.
4. Search shall be made regarding title, abstract, authors and keywords.
5. Users shall be able to use multi-word search terms.
6. Users shall see their previously used tags, in search screen.
7. User shall be able to search with their previously used tags.
8. A search result shall route the user to abstract of the documentation.
9. Users shall use filtered search options; authors, published, title, tag and date.

### Tag Requirements
1. Users shall be able to tag documents.
2. Users shall see the Wikidata URL when a document is tagged.
3. Users shall get tag advices, when a document is tagged.

## Activity Requirements
1. Users shall be able to follow authors.
2. Users shall be able to follow tags.
3. Users shall get notified when there is a new activity on followed subject.

## System Requirements
1. Entrez shall be used for searching action.
2. System shall log every document view.
3. System shall reorder search results depending on logs.
4. System shall log user activity in Activity Stream 2.0 format.

## Admin Requirements
1. Admin shall see all activities, ordered by the most recent.
2. Admin shall see all users.
3. Admin shall be able to send notifications to users.
4. Admin shall be able to delete users.
5. Admin shall be able to see activities of a single user.

# Non-Functional Requirements
## Accessibility
1. The application shall be available in English, German and Spanish.
2. The application shall be used from web browsers.
3. The application shall be used from mobile browsers .

## Maintainability
1. The system shall store the data daily.
2. The system shall be able to be restored with a stored data.
3. The application shall be available 7/24.

## Response time
1. Any API call shall be finished at most 2 seconds.

## Documentation
1. All API calls shall be documented using Swagger.

## Deployment
1. Deployments shall be made in times where user activities are lowest.

## Development environment
1. There shall be a development environment for the application.

## Security
1. All password data shall be stored in hashed format.
2. Information of users shall be stored properly regarding KVKK.