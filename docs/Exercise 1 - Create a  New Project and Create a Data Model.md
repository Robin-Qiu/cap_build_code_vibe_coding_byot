<div class="draftWatermark"></div>

# Exercise 1 - Create a New Project and Create a Data Model

---

In this exercise, we will create an **incident_management** project using SAP Build Code.

## 1. Create a New Project

1. Open your browser and navigate to the SAP Build **Lobby** (landing page).

2. On the login page, enter the credentials provided to you for the session.

3. You should see the central entry point for SAP Build development in SAP BTP. The lobby may already contain multiple projects created in this account.  
   ![SAP Build Lobby with Create button highlighted](vx_images/555218097066810.png)

4. Click **Create**. In the **Objective** step, select the **Application** tile and click **Next**.  
   ![Create Project Objective step with Application selected](vx_images/571945903256176.png)

5. In the **Category** step, select the **Full-Stack** tile and click **Next**.  
   ![Create Project Category step with Full-Stack selected](vx_images/192317965878226.png)

6. In the **Type** step, select **Full-Stack Node.JS** and click **Next**.  
   ![Create Project Type step with Full-Stack Node.JS selected](vx_images/61995739752927.png)

7. In the **Name** step, enter your project name using the following naming convention:

   > **DO NOT USE YOUR OWN PROJECT NAME**  
   > Name your project `incident_managementXXX`, where **XXX** is the user number assigned to you by the speakers/moderators. Do not make up your own number — this avoids deployment clashes with other participants.  
   > Example: if your user number is **007**, your project name should be **incident_management007**.

   Enter a description, leave the **Dev Space** set to **New**, and click **Review** to continue.  
   ![Project Name and Dev Space entry form](vx_images/589446756266232.png)

8. Review the summary details and click **Create**.  
   ![Create Project Summary page with Create button](vx_images/206836329746014.png)

9. Project creation may take **2–3 minutes**. Once done, click on **incident_managementXXX** in the project list to open your storyboard in SAP Build Code.  
   ![SAP Build Lobby with newly created project listed](vx_images/315271025596209.png)

10. Your project storyboard will open. Depending on whether your dev space has already started, this may take several minutes.  
    ![SAP Build Code Storyboard with four empty columns](vx_images/358434344463836.png)

Your project is now ready. SAP Build Code has set up a structured CAP project for you — you can focus on building instead of configuring.

**Summary:** You have created an **incident_management** project based on CAP (Cloud Application Programming Model), ready for data modeling.

---

<br>

## 2. Configure AI Chat

In the following steps, we will configure the **AI Chat** tool in SAP Build Code. You will use it to create a data model that persists business data and exposes it as an OData service.

### 2.1 Open AI Chat

1. Click the manage icon and open the **Command Palette...**.  
   ![Manage menu open with Command Palette option highlighted](vx_images/215985014611462.png)

2. Search for **Chat: Open Chat** and select it.  
   ![Command Palette showing Chat: Open Chat selected](vx_images/590836578354642.png)

3. Read the **Important Notice** and click **OK** to proceed.  
   ![Important Notice dialog about AI provider compliance](vx_images/536943035665545.png)

4. The **Chat** panel opens on the right side. Click the **Manage Language Models** icon at the bottom of the chat input area.  
   ![Chat panel with Manage Language Models icon highlighted](vx_images/372695880421323.png)

5. You may see some preconfigured models by default. Note that these are provided for [limited use and may change or be discontinued at any time](https://help.sap.com/docs/build_code/d0d8f5bfc3d640478854e6f4e7c7584a/071e0b759ae4415e94a0dcaaecf99fd7.html). For production scenarios, configure a dedicated provider such as SAP AI Core, a third-party LLM provider, or GitHub Copilot.  
   ![Language Models dialog with preconfigured SAP Build models](vx_images/345328364625637.png)

### 2.2 Add SAP AI Core as a Language Model Provider

6. In SAP BTP Cockpit, navigate to **Services > Instances and Subscriptions**. Under **Instances**, locate the **SAP AI Core** instance and click **1 key** to open the credentials dialog.  
   ![BTP Cockpit Instances page with SAP AI Core highlighted](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/8c66.png)

7. Click **Copy JSON** to copy the service key credentials to the clipboard.  
   ![SAP AI Core Credentials dialog with Copy JSON button](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/f9ec.png)

8. Back in the **Language Models** dialog, click **+ Add Models...** and select **SAP AI Core** from the provider list.  
   ![Language Models Add Models dropdown with SAP AI Core](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/a8a8.png)

9. Leave the **Group Name** as the default value (`SAP AI Core`) and press **Enter**.  
   ![Group Name prompt with SAP AI Core default value](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/d6c4.png)

10. Paste the service key JSON into the text box and press **Enter**.  
    ![SAP AI Core Service Key input prompt](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/de4e.png)

11. The available LLM models from SAP AI Core will now appear as a new group in the **Language Models** list.  
    ![Language Models showing SAP AI Core group added](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/e414.png)

12. Hover over a model row and click the **Pin Model** icon to pin your preferred models for quick access.  
    ![Language Models dialog with Pin Model button shown](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/7cbd.png)

13. Your pinned models are now visible in the **Pinned** section of the model picker and are ready to use.  
    ![Chat model picker with pinned SAP AI Core models](vx_assets/6c7a4e1c-127c-4a21-8d5e-fa2627a7174f/6281.png)

---

**Summary:** You have created an empty CAP project and configured SAP AI Core as the language model provider in SAP Build Code.
