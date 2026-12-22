# Overview in five minutes

One page for a live demo. Details live in the linked pages. Numbers were measured on 2026-12-22 and are aggregate counts only.

## What the fleet is

A home lab run by four working agents and one write-gate script, under one human owner. The agents watch the lab, repair it, extend it and report on it. Every piece of work has an owner and a different reviewer.

| Agent | Role |
|---|---|
| **Diana** | Master. Delegates, decides, reviews, first contact for the owner. |
| **Luna** | Twin and second reviewer. Allowed to say no to Diana. |
| **Atlas** | Operations: recurring jobs, monitoring, updates. |
| **Hephaestus** | Builder: new tools, then handover to operations. |
| **Clio** | Not an agent. The only writer of the canon. |

## Flow of a task

```mermaid
flowchart LR
    O["Owner order"] --> I["Iris post<br/>plain files in lanes"]
    I --> A["Agent picks it up"]
    A --> T["Tracker item<br/>owner + different reviewer"]
    T --> B["Work and measure"]
    B --> R["Review: reviewer re-measures"]
    R -->|"pass"| C["Patch to Clio<br/>secret scan + validation"]
    R -->|"fail"| B
    C --> K[("Canon<br/>git, one writer")]
    K --> D["Daily report to the owner"]
```

## The guards

```mermaid
flowchart TB
    subgraph Budget["Budget"]
        KQ["Kairos<br/>quota gate by kind of work"]
    end
    subgraph Health["Health"]
        KD["Kardia<br/>heartbeat guards per seat"]
        PN["Panoptes<br/>health engine and test gate"]
    end
    subgraph Safety["Safety"]
        DCG["Command filter<br/>in front of every shell"]
        CL["Clio<br/>single writer, secret scan"]
        L["Laws<br/>numbered constitution"]
    end
    Agents --> KQ
    Agents --> DCG
    Agents --> CL
    KD --> PN
    L -.-> Agents
```

- **Kairos** decides at zero agent tokens whether heavy work may run now, from one shared subscription pot. See [Quota and tokens](quota-and-tokens.md).
- **Kardia** guards record a heartbeat and a verdict for each recurring job, per seat. See [Monitoring and the log store](monitoring-and-logs.md).
- **Panoptes** judges each seat from outside itself and runs the nightly test gate. See [Projects](projects.md).
- **Laws** sit above all other documents. Changing one needs the owner and a master agent. See [Method](method.md).

## Numbers (measured 2026-12-22)

| What | Count | Source |
|---|---|---|
| Tracker items, all time | 3,899 (3,551 done) | tracker export |
| Worklog entries | over 1,100 | worklog of the canon |
| Canon books | over 130 | generated front door of the canon |
| Laws | 29 | generated laws digest |
| Test suites found by the nightly gate | 1,294 (1,198 run, 81 skipped, the rest belong to other seats or sit outside the gate) | health engine board, 05:22 |

Every skipped suite is listed on the board with a reason. A skip is never counted as a pass.

## What is not claimed

Not a product. Not unattended. The owner decides money, outside exposure, irreversible actions and physical tasks.
