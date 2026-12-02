# Research brief

Keep project facts, questions and evidence here. Define runtime knobs, metric rules, commands, routing and paths only in `SKILL.md`. If changing this brief changes scope, version and reapprove the contract before execution.

## Research questions

| ID    | Question                                                                                                       | Evidence that would answer it                                                    |
| ----- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| RQ-01 | What is the best model architecture to forecast when EV charger will be in use and how much energy it will use | it outperforms the baseline of last week's values and all other models we tried/ |
|       |                                                                                                                |                                                                                  |

## Context

- Problem and downstream use: We need to forecast for every time step in a horizon H (currently 24h or 96 steps of 15min) when residential EV chargers will be in use (in use means there is a car connected, doesn't have to be charging) and how much energy will it use during a session (period of being connected)
- Unit of analysis and scope:  preprocessing and modelling
- Known assumptions and limitations: the baseline model of using last weeks values is quite strong. Gradient boosted trees seem to do quite well. Deep learning hasn't performed that well. it's hard to predict which day a session will start
- Terminology: [terms with project-specific meanings]

## Prior work

| Reference or run ID                              | What was actually shown                 | Relevance and limitations                      |
| ------------------------------------------------ | --------------------------------------- | ---------------------------------------------- |
| notebooks                                        | performance of several models           | current state of the work we need to beat this |
| research notes (under the auto research folders) | research directions that have been used | things we tried and why they didn't/ did work  |

## Candidate hypotheses

- **H-01 / RQ-01:** There is a better approach to this problem than using xgboost models
- try different models or modelling approaches to see if we can beat the current performance
