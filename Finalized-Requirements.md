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
## 1. User Requirements
### 1.1 Registration/Login Requirements
1.1.1 Users shall be able to register with a valid username.
1.1.2 Password of a user shall contain only alphanumeric characters.

### 1.2 Search Requirements
1.2.1 Users shall be able to search documents from PubMed.
1.2.2 Search shall be made regarding title, abstract, authors and keywords.
1.2.3 Users shall be able to use multi-word search terms.
1.2.4 Users shall see their previously used tags, in search screen.
1.2.5 User shall be able to search with their previously used tags.
1.2.6 A search result shall route the user to abstract of the documentation.
1.2.7 Users shall use filtered search options; authors, published, title, and tag.

### 1.3 Tag Requirements
1.3.1 Users shall be able to tag documents.
1.3.2 Users shall access the Wikidata URL when a document is tagged.

## Activity Requirements
1. Users shall be able to follow authors.
2. Users shall be able to follow tags.
3. Users shall get notified when there is a new activity on followed subject.

## 2. System Requirements
2.1 Entrez shall be used for searching action.
2.2 System shall log every document view.
2.3 System shall reorder search results depending on logs.
2.4 System shall log user activity in Activity Stream 2.0 format.

## 3. Admin Requirements
3.1 Admin shall see all activities, ordered by the most recent.
3.2 Admin shall see all users.
3.3 Admin shall be able to send notifications to users.
3.4 Admin shall be able to delete users.
3.5 Admin shall be able to see activities of a single user.

# 4. Non-Functional Requirements
## 4.1 Accessibility
4.1.1 The application shall be available in English, German and Spanish.
4.1.2 The application shall be used from web browsers.
4.1.3 The application shall be used from mobile browsers .

## 4.2 Maintainability
4.2.1 The system shall store the data daily.
4.2.2 The system shall be able to be restored with a stored data.
4.2.3 The application shall be available 7/24.

## 4.3 Response time
4.3.1 Any API call shall be finished at most 2 seconds.

## 4.4 Documentation
4.4.1 All API calls shall be documented using Swagger.

## 4.5 Deployment
4.5.1 Deployments shall be made in times where user activities are lowest.
4.5.2 Deployments shall be made with continous integration.

## 4.6 Development environment
4.6.1 There shall be a development environment for the application.

## 4.7 Security
4.7.1 All password data shall be stored in hashed format.
4.7.2 Information of users shall be stored properly regarding KVKK.