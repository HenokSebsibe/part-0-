This IS The MerMaind Diagram.

sequenceDiagram
    participant browser
    participant server

    Note over browser: User writes a note and clicks Save

    browser->>server: POST /new_note (Form data: note=<text>)
    activate server
    Note over server: Server saves the note
    server-->>browser: HTTP 302 Redirect (/notes)
    deactivate server

    browser->>server: GET /notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET /main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET /main.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    Note over browser: Browser executes main.js

    browser->>server: GET /data.json
    activate server

    The end
    server-->>browser: JSON containing all notes
    deactivate server

    Note over browser: Callback function renders the updated note list
```
