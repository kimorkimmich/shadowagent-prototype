# ShadowAgent — Prototype architecture

```text
                 SHADOWAGENT CONSOLE
     ┌──────────────────────────────────────────┐
     │ Overview · Discovery · Firewall · Logs   │
     │ Attack Lab · Policies · Approval Queue   │
     └──────────────────────┬───────────────────┘
                            │ demo events
                 ┌──────────▼──────────┐
                 │ Browser policy demo │
                 │ CLEAN / TAINTED     │
                 │ rule evaluation     │
                 │ approval + audit    │
                 └──────────▲──────────┘
                            │ simulated tool calls
          ┌─────────────────┴─────────────────┐
          │                                   │
   Untrusted content                    Sensitive action
   PDF / webpage                        secret / POST /
   marks session TAINTED                shell / email
          │                                   │
          └──────────────► Policy gate ◄──────┘
                              │
                      ALLOW / BLOCK /
                       HUMAN REVIEW
```

The browser prototype demonstrates the intended workflow. In a real system, the policy decision and enforcement point must live in a trusted backend/tool gateway, not in a client-side dashboard.
