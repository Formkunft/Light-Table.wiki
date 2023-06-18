```mermaid
sequenceDiagram
    participant LT as Light Table
    participant RC as RestorationCoordinator
    participant CR as ComponentsRestoration
    actor user
    LT ->> RC: restore info
    note over LT,RC: base and comp data
    opt contains components
        RC ->> CR: create with comp subject and base font
        note right of CR: copy comp font as temp font
        note right of CR: create store (subject, presented layer, plan)
        RC ->> CR: present as sheet window
        loop presented layer or plan changes
            note right of CR: copy presented layer from temp font and apply plan
            note right of CR: display presented layer unchanged and with plan applied
            user -->> CR: pick presented layer
            user -->> CR: modify plan
        end
    end
```