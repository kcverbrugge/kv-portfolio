Title: Aurora Serverless v2
Context: Production database for forms and minigame leaderboard scores.
Decision: Scales to bursts in activity (Aurora Capacity Units) and is billed per second of use. Pauses compute after an idle window, but storage billing still applies. Decouples compute from storage, has multi AZ to handle failovers for reader and writer instances.
Consequences: Expensive for stead workloads. Cold starts and waking from zero can take up to 15 seconds. 
Date: 2026-12-20