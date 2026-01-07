# Add an Agent and Implement the CD

## Overview
Agents are workers that run jobs in your pipeline. CD is Continuous Delivery (or Deployment), where code goes to production automatically. Connecting agents to your server ensures tasks are distributed effectively. Security is crucial when managing agents; never commit keys.

## Key Points
*   **Polling Agents**: Safely run behind firewalls compared to listening agents.
*   **Key Rotation**: Always rotate your agent keys regularly.
*   **Permissions**: Explicitly define what the agent can do in the environment.
