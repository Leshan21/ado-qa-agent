# Autonomous QA Agent for Azure DevOps (`ado-qa-agent`)

An autonomous, fully Dockerized QA Agent for **Azure DevOps Pull Requests** targeting `main`.  
It spins up the **Application Under Test (AUT)** + dependencies in Docker, extracts **Acceptance Criteria** from linked Azure DevOps User Stories, grounds tests against the live UI using **`@playwright/mcp`** & **Playwright Test Agents** (with optional **`Midscene.js`** visual assertions), executes Playwright tests, and reports pass/fail results back to the PR.

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph ADO["Azure DevOps"]
        PR["PR Created / Updated -> main"]
        Policy["Branch Policy: Build Validation"]
        WIT["Work Items API (Acceptance Criteria)"]
        GitAPI["Git API (PR Diff)"]
        ThreadAPI["PR Threads API (Review Comment)"]
        TestTab["Tests Tab & Artifacts"]
    end

    subgraph Runner["Azure Pipelines Agent (ubuntu-latest)"]
        Checkout["Checkout PR Branch + Fetch main"]

        subgraph DockerNet["Isolated Docker Compose Network (qa-net)"]
            DB["db / mock-api Container (seed.sql)"]
            App["tested-app Container (Built from PR, :3000)"]

            subgraph QAContainer["qa-agent Container (mcr.microsoft.com/playwright)"]
                Glue["1. ADO Glue (adoClient.ts)"]
                MCP["2. @playwright/mcp (Live A11y Tree)"]
                Agents["3. Playwright Test Agents (Planner -> Generator -> Healer)"]
                Mid["4. Midscene.js (Optional Visual/YAML Fallback)"]
                Rep["5. PR Reporter (prReporter.ts)"]
            end
        end
    end

    LLM["LLM API (Azure OpenAI / Gemini / Claude)"]

    PR --> Policy --> Checkout
    Checkout --> DB
    Checkout --> App
    Checkout --> QAContainer

    DB <--> App
    Glue <-- "System.AccessToken" --> WIT
    Glue <-- "System.AccessToken" --> GitAPI
    Glue --> Agents
    Agents <--> MCP
    MCP <--> App
    Agents <--> LLM
    Agents -. "Complex visual check" .-> Mid
    Mid <--> App
    Mid <--> LLM
    Agents --> Rep
    Mid --> Rep
    Rep --> ThreadAPI
    Rep --> TestTab
```

## Planned Features & Roadmap

See the [Milestones](https://github.com/Leshan21/ado-qa-agent/milestones) and [Issues](https://github.com/Leshan21/ado-qa-agent/issues) for the full feature-by-feature implementation plan:

1. **Phase 1: Dockerized Environment & Tested App Stack** (`Dockerfile`, `docker-compose.qa.yml`, `seed.sql`, `Dockerfile.qa-agent`)
2. **Phase 2: Azure DevOps Integration Glue** (`adoClient.ts`, `prReporter.ts`, `azure-pipelines.yml` & Branch Policies)
3. **Phase 3: AI Test Planning & Live DOM Grounding** (`@playwright/mcp`, Playwright `Planner` & `Generator`, `seed.spec.ts`)
4. **Phase 4: Bounded Self-Healing & Visual Fallback** (Playwright `Healer`, `Midscene.js` `aiAssert`)
5. **Phase 5: Security, Guardrails & Observability** (Token/retry budgets, prompt-injection isolation, artifact publishing)
