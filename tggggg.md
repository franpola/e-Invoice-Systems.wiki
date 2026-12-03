```mermaid

A([Request]) --> S1["Step 1:<br/>Detection and Initiation"]
S1 --> S2["Step 2:<br/>Registration"]
S2 --> S3["Step 3:<br/>Classification"]
S3 --> S4["Step 4:<br/>Investigation and Escalation"]
S4 --> S5["Step 5:<br/>Resolution"]
S5 --> S6["Step 6:<br/>Closure"]
S6 --> Z([Request closed])

A --> M["Monitoring"]
M --> D{"Detection"}
D -- Yes --> S2
D -- No --> M
```

classDef term fill:#3b6ea5,stroke:#3b6ea5,color:#fff;
class A,Z term;


