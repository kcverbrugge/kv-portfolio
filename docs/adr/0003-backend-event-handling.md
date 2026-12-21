Title: Lambda
Context: In production environment, service that runs backend code (Lambda Functions) will be used for minigames and form submissions.
Decision: Works in the serverless architecture. Cost-effective-- only charges for the exact milliseconds the backend code runs, so will not charge if no one visits the site. Auto-scaling-- instances are automatically created to handle traffic spikes.
Consequences: Cold starts occur when a lambda function has not been used recently, but this is only a few hundred milliseconds of cost. Functions have an execution limit of 15 minutes, or 30 seconds if routed through API gateway. Local development and debugging is fragmented and requires extra tooling.
Date: 2026-12-20