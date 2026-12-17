# Daily Weather Report Automation Workflow Using n8n

## Project Overview

The Daily Weather Report Automation is a workflow built with n8n to automate the retrieval of current weather information and deliver weather updates through Gmail.

The workflow uses OpenWeatherMap to retrieve current weather information and evaluates the temperature using conditional logic.

Based on the temperature, the workflow follows one of two routes:

- **Below 20°C:** Sends an email notification with a cold-weather message.
- **20°C or above:** Sends an alternative email notification.

The workflow is configured to run automatically every morning at **7:00 AM**.

## Automation Need

Checking weather conditions manually every morning can become repetitive, especially when the information is needed before starting the day's activities.

The need was to automate the retrieval of current weather information, evaluate the temperature and send an appropriate email notification every morning at 7:00 AM.

The automation should send different notifications depending on the temperature:

- Below 20°C: Send a cold-weather notification with a reminder to dress warmly.
- 20°C or above: Send an alternative notification indicating that the weather is relatively warm.

## Project Objectives

- Automate the retrieval of current weather information.
- Integrate OpenWeatherMap with n8n.
- Apply conditional logic based on temperature.
- Send different email notifications depending on the temperature.
- Schedule the workflow to run every morning at 7:00 AM.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and conditional logic |
| OpenWeatherMap | Retrieves current weather information |
| Gmail | Delivers automated weather notifications |

## Workflow Architecture

The workflow consists of five main nodes:

```text
Schedule Trigger
       |
       v
 OpenWeatherMap
  Current Weather
       |
       v
 If Temperature < 20°C
       |
       +------------------+
       |                  |
      TRUE               FALSE
       |                  |
       v                  v
 Gmail Notification  Gmail Notification
 Below 20°C           20°C or Above
```

## Step-by-Step Implementation

### Step 1: Create a Workflow in n8n

I created a new workflow in n8n and named it:

**Daily Weather Report Automation Workflow**

This workflow serves as the main environment for building and managing the automation.

### Step 2: Configure the Schedule Trigger

I added the Schedule Trigger node to initiate the workflow automatically.

<img width="1366" height="721" alt="Schedule Trigger Node" src="https://github.com/user-attachments/assets/f8d69ce3-de69-4bb6-97a8-31c72a689197" />


The trigger was configured to run every day at **7:00 AM**.

This ensures that the workflow starts automatically each morning without requiring manual execution.

### Step 3: Configure OpenWeatherMap

I added the OpenWeatherMap node and selected the **Current Weather** operation.

<img width="1366" height="721" alt="OpenWeatherMap Node" src="https://github.com/user-attachments/assets/aa92c652-367f-4d8a-ab1f-0e9df300200e" />

This node retrieves current weather information, which is then passed to the next node for temperature evaluation.

### Step 4: Configure the If Node

After retrieving the weather information, I added an If node to evaluate the temperature.

<img width="1366" height="721" alt="If Node" src="https://github.com/user-attachments/assets/1511eac8-5e7b-44cd-ad19-1826857658ed" />

The condition checks whether the temperature is below 20°C.

The If node creates two possible execution paths:

**True Branch: Temperature Below 20°C**

When the temperature is below 20°C, the workflow follows the True branch and proceeds to the corresponding Gmail node.

**False Branch: Temperature 20°C or Above**

When the temperature is not below 20°C, the workflow follows the False branch and proceeds to the second Gmail node.

This covers temperatures of 20°C or above.

### Step 5: Configure Gmail Notifications

I added two Gmail nodes, with each node connected to one of the If node's output branches.

Each Gmail node is configured to send a different weather notification depending on the temperature condition.

**Gmail Notification 1: Temperature Below 20°C**

This branch sends an email notification when the temperature is below 20°C.

The message informs the recipient that the morning is chilly and reminds them to dress warmly.

<img width="1366" height="721" alt="Temperature Below 20°C Gmail Node" src="https://github.com/user-attachments/assets/1483d441-caf9-4cee-a7c3-bb1aaaec6e12" />

**Gmail Notification 2: Temperature 20°C or Above**

This branch sends an alternative email notification when the temperature is 20°C or above.

The message informs the recipient that the weather is relatively warm and encourages them to prepare for the day.

<img width="1366" height="721" alt="Temperature 20°C or above 20°C Gmail Node" src="https://github.com/user-attachments/assets/9a49a969-1551-4eff-a13b-3336070330d3" />

### Step 6: Test the Workflow

After configuring the workflow, I tested both conditional branches to confirm that the correct Gmail notification was sent for each temperature condition.

Both branches were tested successfully.

<img width="1366" height="580" alt="True Branch Test Case (Kwara, NG)" src="https://github.com/user-attachments/assets/67823975-d78a-4bd8-b344-389a0824a805" />

<img width="1366" height="576" alt="False Branch Test Case (Lagos, NG)" src="https://github.com/user-attachments/assets/782b7292-869f-421e-a582-cadd75bfdd4d" />

## Testing and Validation

The workflow was tested using the two temperature conditions.

| Test Scenario | Expected Behaviour | Result |
|---|---|---|
| Temperature below 20°C | Sends the cold-weather email notification | Successful |
| Temperature 20°C or above | Sends the alternative email notification | Successful |

Testing confirmed that the If node correctly directs execution to the appropriate Gmail node based on the temperature condition.

### Workflow Overview

<img width="1366" height="577" alt="Workflow Screenshot" src="https://github.com/user-attachments/assets/cd8b20ef-6427-4db2-ac8a-d54cdf9c6412" />

### Gmail Notifications

<img width="480" height="1014" alt="Temperature Below 20°C Email Report" src="https://github.com/user-attachments/assets/2956d545-0c64-4e3c-8298-0555e5d04fdf" />

<img width="480" height="1001" alt="Temperature 20°C or Above 20°C Email Report" src="https://github.com/user-attachments/assets/30acb063-8917-488e-9a5a-79da347b8aaa" />

### Workflow Execution

<img width="304" height="438" alt="Executions" src="https://github.com/user-attachments/assets/5177be7e-0970-4550-99cd-7015ba019022" />

## Key Concepts Learned

Working on this project provided practical experience with:

- Building scheduled workflows in n8n.
- Integrating OpenWeatherMap into an automation workflow.
- Retrieving current weather information.
- Implementing conditional logic using the If node.
- Creating separate execution branches.
- Integrating Gmail for automated email notifications.
- Testing and validating workflow execution.

## Conclusion

The Daily Weather Report Automation demonstrates how n8n can be used to retrieve current weather information, apply conditional logic and deliver automated email notifications.

Rebuilding this automation in n8n after implementing similar versions with Zapier and Make.com provided an opportunity to explore another workflow automation platform and understand how different tools can achieve the same automation objective.

The project also reinforced the importance of testing each execution path to ensure that an automation behaves as expected.
