The workflow starts with a Chat Trigger that receives customer support requests from the user.

The request is sent to an AI Agent configured as a customer support assistant. The agent answers general customer-support questions and follows the rules defined in the system prompt.

A Gmail Tool is connected to the AI Agent. When the user reports a billing-related issue, such as a payment problem, refund request, invoice issue, or duplicate charge, the agent automatically uses the Gmail Tool to send a billing support request to the support team.

The workflow was tested with general support questions, billing requests, investment advice requests, and jailbreak attempts. The agent responded appropriately and sent an email only for billing-related issues.
