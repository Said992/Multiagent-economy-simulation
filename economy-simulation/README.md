# Autonomous Economy & Taxation Simulation

An agent-based simulation of a mixed human–AI economy, developed as a collaborative Computer Engineering project at Malmö University in 2026.

![NetLogo](https://img.shields.io/badge/NetLogo-7.0.3-2563EB?style=flat-square)
![Multi-agent systems](https://img.shields.io/badge/Multi--agent-Systems-334155?style=flat-square)
![Simulation](https://img.shields.io/badge/Agent--based-Modeling-0F766E?style=flat-square)
![Testing](https://img.shields.io/badge/BehaviorSpace-Experiments-6D28D9?style=flat-square)

## Overview

The model explores how automation, employment, consumption and taxation interact in a simplified economy. A firm can employ human workers or use machine workers based on production needs and productivity relative to costs. Households earn income, purchase goods and save money, while a government collects taxes, manages its budget and provides financial support.

Machine workers contribute to production but do not consume goods in the model. This makes it possible to explore the feedback between automation, household purchasing power and business demand.

## System Architecture

```mermaid
flowchart TD
    F["Firm<br/>Production, stock, prices and revenue"]
    H["Households<br/>Employment, consumption and savings"]
    M["Machine workers<br/>Productivity and operating costs"]
    G["Government<br/>Taxation, budget and welfare"]

    F -->|"Job offers, wages, products"| H
    H -->|"Labor, orders and demand"| F
    F -->|"Investment and operating costs"| M
    M -->|"Production capacity"| F
    F -->|"Taxes and requests"| G
    H -->|"Income and aid requests"| G
    G -->|"Tax decisions and business support"| F
    G -->|"Net income and welfare"| H
```

The model uses separate NetLogo agent breeds, modular source files and a shared messaging library for inter-agent communication. Reactive, proactive and social behaviors determine how agents respond to incoming messages and changing economic conditions.

## Simulation Features

| Component | Behavior modeled |
| --- | --- |
| Firm | Human and machine labor decisions, production capacity, demand forecasting, product inventory, pricing, revenue, expenses and profit |
| Households | Employment, household productivity, consumption, budgeting, savings and financial state |
| Government | Tax decisions, assistance to households and evaluation of firm expansion |
| Machine workers | Production capacity, fixed investment, maintenance and machine taxation parameters |
| Observer | Unemployment tracking, profitability and economic-crisis monitoring |

### Scenario parameters and metrics

The interface includes adjustable machine fixed costs, maintenance costs and machine taxation. It also provides plots and monitors for:

- Firm production, costs, demand, money and workforce.
- Product prices and stock levels.
- Government budget and spending.
- Household employment, wealth, savings and financial state.
- Average household happiness.

The simulation is designed for exploratory scenario comparisons; its outputs are not empirical forecasts or validated economic policy recommendations.

## My Contributions

**Said Moussa Isman** — group member and software contributor.

My work focused on the firm agent and coordination between the simulation components. The original source logbooks document my contributions to:

- Reactive, proactive and social behavior of the firm agent.
- Dynamic demand and the store mechanism, including food, supplies and sales revenue.
- Debugging, simplifying code and adding checks for firm logic.
- Observer routines for world updates, coordination between firms and households, movement and worker visibility.
- Integration testing with the team.

The source also records subsequent contributions from other team members. This repository preserves the original attribution rather than presenting the complete model as an individual project.

## Code Organization

| File | Purpose |
| --- | --- |
| [HybridTemplate.nlogox](HybridTemplate/HybridTemplate.nlogox) | Main simulation, graphical interface and BehaviorSpace experiments |
| [firm.nls](HybridTemplate/firm.nls) | Firm decisions, production, market and workforce logic |
| [household.nls](HybridTemplate/household.nls) | Household behavior and financial decision-making |
| [government.nls](HybridTemplate/government.nls) | Taxation, state budget and support decisions |
| [environment.nls](HybridTemplate/environment.nls) | Environment and worker movement |
| [observer.nls](HybridTemplate/observer.nls) | Economic monitoring and coordination |
| [globals.nls](HybridTemplate/globals.nls) | Shared simulation state |
| [libraries/](HybridTemplate/libraries/) | Original BDI, communication and simulation support libraries |
| [testlibrary/](HybridTemplate/testlibrary/) | Test procedures included by the main model |
| [.github/workflows/](.github/workflows/) | Original branch-specific CI workflow |

## Running the Model

1. Install NetLogo Desktop 7.0.3, the version specified by the original model.
2. Open `HybridTemplate/HybridTemplate.nlogox` in NetLogo. Keep the included `.nls` files in their original relative locations.
3. Set the machine cost and tax parameters using the interface sliders.
4. Click **setup** to initialize the environment.
5. Click **go** for continuous simulation, or **go one step** to advance one tick at a time.
6. Observe the plots and agent behavior. Reset the model before comparing scenarios.

## Testing

The main model includes three named BehaviorSpace experiments:

- `test-firm`
- `test-household`
- `test-government`

The original GitHub Actions workflow selects one of these experiments when a pull request from the corresponding component branch targets `trunk`. Its configuration is included for reference; it does not automatically run all three experiments on every push.

See [implementation and testing notes](docs/implementation-notes.md) for reproduction details and limitations.

## Project Status

This is an academic group-project archive. The current model and all referenced source modules are included. Historical template files and an early template recording are preserved separately in the original version-control folder.

The archive has been checked for file integrity and missing model includes, but the simulation and its test experiments have not been executed as part of this portfolio packaging.

[Original project description](docs/original-project-readme.md)
