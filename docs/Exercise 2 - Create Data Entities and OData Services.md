<div class="draftWatermark"></div>

# Exercise 2 - Create Data Entities and OData Services

---

In this exercise, you will import a Business Partner service from S/4HANA Cloud, use AI Chat to generate data entities, expose them as an OData service, and preview the result with sample data.

## 1. Import Business Partner from S/4HANA Cloud

1. Click **+** under **External Resources**.  
   ![Storyboard External Resources plus button highlighted](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/232d.png)

2. Select **ADOPTION_LAB_API_BUSINESS_PARTNER** as the service (labeled **1**) and enter `/` as the **Service Path** (labeled **2**). Then select the **A_BusinessPartner** entity (labeled **3**) to inspect its attributes.  
   ![Add Resource panel with ADOPTION_LAB_API_BUSINESS_PARTNER selected](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/9bd9.png)

3. Click the **Live Data** tab to verify that data from S/4HANA Cloud is accessible.  
   ![Live Data tab showing BusinessPartner records](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/53c.png)

4. Click **Add to Project** to import the data source.  
   ![Add to Project button highlighted](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/198d.png)

5. Confirm that the new external resource **ADOPTION_LAB_A...** appears in the **External Resources** column of the Storyboard.  
   ![Storyboard showing ADOPTION_LAB_A external resource added](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/7058.png)

---

## 2. Generate Data Entities with AI Chat

1. Paste the following prompt into AI Chat and press **Enter** to send it.

   ```
   Define the data model with the following entities:
   - **Incidents**: The core entity to track support tickets, including a title, a customer (associated with a Business Partner ID), and associations to Status and Urgency.
   - **Conversations**: To hold the message history for each incident.
   - **Status**: A code list for incident status (e.g., New, In Process, Closed).
   - **Urgency**: A code list for incident urgency (e.g., High, Medium, Low).
   ```

   ![AI Chat panel with data model prompt entered](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/457f.png)

2. Review the AI Chat output in the right panel and verify the newly created data models in the **Data Models** column of the Storyboard.  
   ![Storyboard Data Models column and AI Chat summary](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/94af.png)

3. Click on an entity (e.g., **Incidents**) in the Data Models column to reveal the context menu, then click **Open in Graphical Modeler** to inspect the entity relationships.  

![Incidents entity with Open in Graphical Modeler option](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/3ff0.png)

   ![Graphical Modeler entity relationship diagram](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/eae7.png)

4. Once the data models look correct, ask the AI assistant to expose them as an OData service:

   ```
   Expose all data entities as OData web service.
   ```

   Click **Keep** to save the changes.  
   ![Services column with IncidentsService and Keep button](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/2f77.png)

---

## 3. Preview the Project

1. Ask the AI assistant to preview the project:

   ```
   Preview the project
   ```

   When prompted with **Allow task run?**, select your preferred option (e.g., **Allow in this Workspace**).  
   ![Allow task run dialog with workspace options](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/bed0.png)

2. A terminal window will open running `npm install`. When prompted with **Ok to proceed? (y)** to install the required Node package, press **Enter** to confirm.  
   ![Terminal npm install output with node install prompt](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/3799.png)

3. A second authorization request will appear in the AI Chat panel asking to run **npx cds watch**. Click **Allow** to continue.  
   ![AI Chat npx cds watch bash command confirmation](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/74bf.png)

4. If any errors occur, the AI will attempt to fix them automatically. Review and allow the bash command operations as needed.  
   ![AI Chat fixing npm error with bash command allow dialog](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/d238.png)  
   ![Bash command dialog to allow npx cdsse](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/48c7.png)

5. Once `cds watch` is running in the background, click the terminal icon (top-right of the command block in AI Chat) to open the terminal panel.  
   ![AI Chat cds watch output with terminal icon highlighted](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/ca5f.png)

6. Once the preview is running, the terminal will show output similar to the following, with the server listening on `http://localhost:4004`.  
   ![Terminal CDS server running on localhost 4004](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/307e.png)

7. The AI Chat panel will display a **Preview Ready** summary. Click the `http://localhost:4004` URL in the table to open the preview in your browser.  
   ![AI Chat Preview Ready panel with localhost 4004 URL](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/f3e3.png)

8. The CDS server welcome page lists all service endpoints.  
   ![CDS Server welcome page with service endpoints](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/5334.png)

9. Opening an individual entity (e.g., **Incidents**) will return an empty result — this is expected before sample data is added.  
   ![Incidents endpoint returning empty JSON array](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/1fde.png)

---

## 4. Generate Sample Data

1. Ask the AI assistant to generate sample data:

   ```
   Generate meaningful sample data for the CAP project.
   ```

2. Review the generated sample data summary in AI Chat (four CSV files: Status, Urgency, Incidents, Conversations) and click **Keep** to save it.  
   ![AI Chat sample data summary with Keep button](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/7562.png)  
   After saving, open the Incidents endpoint in your browser with `$expand=status,urgency,conversations` to verify the populated records.  
   ![Browser Incidents OData response with sample data](vx_assets/c9e9d45c-ae08-4bb7-9da5-ef0fe875e2f3/2696.png)

---

**Summary:** You have successfully created data models, exposed them as OData web services, previewed the project, and populated it with sample data.
