# Website Customer Inquiry Automation Using n8n

## Project Overview

The Website Customer Inquiry Automation is a workflow built with n8n to automate the handling of customer inquiries.

This project is another implementation of the customer inquiry automation previously built using Zapier and Make.com.

The n8n version introduces a different approach to handling customer submissions, storing inquiry information, notifying the team, and routing customers based on their selected budget.

This implementation uses the n8n Form Trigger to receive customer submissions, n8n Data Tables to store inquiry information, and Gmail to send team notifications and customer email responses.

The workflow also separates the three customer budget categories into individual routing paths, with each category receiving its corresponding email response.

## Business Problem

When customers submit inquiries, their information needs to be collected, stored, and reviewed by the appropriate team.

Handling these inquiries manually can make the process less efficient, particularly when different customer budgets require different responses.

This project demonstrates how n8n can automate the inquiry-handling process, notify the team when a new inquiry is received, store customer information, and send appropriate email responses based on budget categories.

## Project Objectives

- Automate customer inquiry handling using n8n.
- Receive customer submissions through an n8n Form Trigger.
- Process incoming customer information.
- Store customer inquiry information in n8n Data Tables.
- Notify the team when a customer inquiry is received.
- Route inquiries into three separate budget categories.
- Send personalised email responses based on the customer's selected budget.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n | Building and managing the automation workflow |
| n8n Form Trigger | Initiating the workflow when a customer submits the form |
| n8n Data Tables | Storing customer inquiry information |
| Gmail | Sending team notifications and customer email responses |

## Workflow Implementation

### Step 1: Configure the Form Trigger

The n8n Form Trigger node was configured to initiate the workflow whenever a customer submits the inquiry form.

Once a submission is received, the customer's information is passed to the subsequent workflow nodes for processing.

### Step 2: Prepare Customer Information

A Prepare Data node was added to process and prepare the incoming customer information for the subsequent workflow steps.

### Step 3: Store Inquiry Information in n8n Data Tables

The Insert into Data Table node was configured to store customer inquiry information in n8n Data Tables.

This provides a central location for storing the submitted customer records.

Unlike the previous Make.com implementation, which used Google Sheets, this version uses n8n's Data Tables for data storage.

### Step 4: Extract the Customer's First Name

An Extract First Name node was added to extract the customer's first name from the submitted information.

This allows the extracted name to be used in the subsequent email communication.

### Step 5: Send Team Notification

A Gmail node was added to send an email notification to the team when a customer submits an inquiry.

This keeps the team informed about incoming customer submissions.

### Step 6: Introduce a Delay

A Wait node was added after the team notification step.

This introduces a delay before the workflow proceeds to the customer email response stage.

The delay was included to avoid making the customer feel that a bot was responding immediately to their submission.

### Step 7: Configure Budget-Based Routing

A Switch node was added to evaluate the customer's selected budget and direct the inquiry into one of three separate routes.

The three routing categories are:

| Route | Budget Category | Customer Response |
|---|---|---|
| Route 1 | Below $500 | Dedicated email explaining that the current service offerings may not be suitable for the customer's budget |
| Route 2 | $500–$1,000 | Email acknowledging the inquiry and confirming that the team will review the customer's requirements |
| Route 3 | Above $1,000 | Email acknowledging the inquiry and confirming that the team will review the customer's requirements |

Unlike the Make.com implementation, where the $500–$1,000 and Above $1,000 categories shared the same route and email response, this version handles all three budget categories separately.

### Step 8: Configure Customer Email Responses

Gmail nodes were added to the three Switch routes to send customer email responses.

Each route has its own email response, ensuring that customers receive a message appropriate to their selected budget category.

The extracted first name is available for personalising the customer email communication.

### Step 9: Test and Publish the Workflow

The workflow was rebuilt with the different nodes and routing conditions described above.

## Workflow Structure

The overall workflow follows this sequence:

```text
       n8n Form Trigger
              |
              v
         Prepare Data
              |
              v
    Insert into Data Table
              |
              v
      Extract First Name
              |
              v
    Team Notification Email
              |
              v
             Wait
              |
              v
           Switch
              |
        _____|_____
       |     |     |
       v     v     v
    Below  $500-  Above
    $500   $1,000 $1,000
       |     |     |
       v     v     v
  Gmail Customer Email Responses
```

## Key Differences from Previous Implementations

This project is the third implementation of the Website Customer Inquiry Automation, following the Zapier and Make.com versions.

The n8n implementation introduces the following changes:

- **Form Trigger:** Uses the n8n Form Trigger to initiate the workflow when a customer submits an inquiry.
- **Database Integration:** Uses n8n Data Tables instead of Google Sheets to store customer inquiry information.
- **Team Notification:** Includes a Gmail notification to inform the team when a new inquiry is received.
- **Separate Budget Routing:** Uses a Switch node to direct the three budget categories into individual routes.
- **Customer Email Responses:** Each budget category has its own dedicated Gmail response node.
- **Wait Node:** Introduces a delay before sending the customer email response.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Building workflow automations using n8n.
- Using the n8n Form Trigger to initiate workflows.
- Processing customer information using workflow nodes.
- Using n8n Data Tables to store information.
- Extracting customer information for email personalisation.
- Implementing team email notifications with Gmail.
- Using Wait nodes to introduce delays in workflows.
- Configuring Switch nodes for multiple conditional routing paths.
- Sending personalised email responses based on customer information.
- Rebuilding the same business automation using different automation platforms.

## Conclusion

The Website Customer Inquiry Automation using n8n demonstrates another approach to solving the same business problem through workflow automation.

By introducing n8n Data Tables, team notifications, a Wait node, and separate budget-based routing, this implementation differs from the earlier versions built with Zapier and Make.com.

Building the same automation across three platforms has provided an opportunity to explore different tools, understand their capabilities, and develop different approaches to solving real business problems.
