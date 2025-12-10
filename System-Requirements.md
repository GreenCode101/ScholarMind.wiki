## Functional Requirements

### A. Authentication
* R1. The user shall be able to log in or sign up.


###  B. Query Input & Document Management
* R2. The user shall be able to input keywords, topics, or research questions.
* R3. The user shall submit the input using a "Send" button.
* R4. The system shall display a ranked list of similar documents with metadata (title, author, etc.).
* R5. The user shall be able to navigate the list or skip it entirely.
* R6. The user shall be able to discard documents, leaving at least one selected.
* R7. The user shall be able to upload a PDF to customize the document set.
* R8. The user shall be able to save the selected documents and proceed.

###  C. Initial Chatbot
* R: Once the user saved the documents, the user shall see a chatbot interface to chat about the scientific terminology
* R: The User shall see buttons representing the actions such as (Chat - Generate Knowledge Graph)


### D. Knowledge Graph
* R9. The system shall generate a knowledge graph where the user’s topic is the highlighted main node.
* R10. Hovering an ancestor node shall highlight it and its relation to the main topic.
* R11. Hovering a descendant node shall highlight it and its dependency on the main topic.
* R12. Other nodes shall be displayed farther away to indicate looser relations.
* R13. The user shall be able to click any node to open detailed content.


###  E. Explanation & Chat
* R14. When a node is clicked, the system shall generate a scientific explanation in a chat interface.
* R15. The generated explanation shall include backlinks to all ancestor and descendant nodes relevant to it.
* R16. The chat shall be saved automatically.


###  F. Side Notebook
* R17. The user shall be able to open an optional side notebook alongside the chat.
* R18. The user shall be able to add selected chat content to the notebook in structured format.
* R19. The user shall be able to request “Summarize and Add to Notebook.”
* R20. The user shall be able to freely edit the notebook.
* R21. The user shall enable or disable automatic backlink generation in the notebook.


###  G. Project Management
* R22. Graphs, chats, and notebooks shall be stored together as a research project with an editable name.
* R23. The user shall be able to track references for each generated explanation.