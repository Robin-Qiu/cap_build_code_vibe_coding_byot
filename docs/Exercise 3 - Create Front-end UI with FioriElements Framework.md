<div class="draftWatermark"></div>

# Exercise 3 - Create UI with Fiori Elements Framework

---

In this exercise, you will create a front-end UI using the Fiori Elements wizard, then use AI Chat to tune the UI labels, add change tracking, and enhance the incidents table with a progress indicator.

![Completed incidents list with Progress column](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/3226_1.png)

---

## 1. Create the UI with the Wizard

1. In the storyboard, click the **+** button under the UI Applications section.  
   ![Storyboard UI Applications plus button](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/37dd.png)

2. Choose **List Report Page** and click **Next**.  
   ![Fiori generator Template Selection List Report Page](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/9202.png)

3. Set the **Data Source** to **Use a Local CAP Project** and select **IncidentsService (Node.js)** from the **OData Service** dropdown.  
   ![Data Source selection with IncidentsService dropdown](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/e08e.png)

4. On the **Entity Selection** step, confirm that the **Main Entity** is set to **Incidents** and the **Table Type** is **Responsive**, then click **Next**.  
   ![Entity Selection with Incidents entity highlighted](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/349a.png)

5. Enter **incidents000** as the **Module Name** and **Manage Incidents** as the **Application Title**, then click **Finish**.  
   ![Project Attributes with module name and title](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/b3c2.png)

6. The new **incidents000** application appears in the storyboard. The **Page Map** opens on the right, showing the **IncidentsList** and **IncidentsObjectPage**.  
   ![Storyboard with incidents000 app and Page Map](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/8227.png)

7. In the preview browser, click the **/incidents000/webapp** link to open the application.  
   ![CDS server page with incidents000 webapp link](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/17cd.png)

8. The application opens showing a list of incidents. Note that the column headers still display raw technical names such as **customer_ID**, **status_code**, and **urgency_co...**.  
   ![Initial incidents list with raw column headers](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/a354.png)

---

## 2. Tune the UI with AI Chat

1. Ask the AI assistant to improve the UI labels:

   ```
   Adjust the UI labels and make them more readable.
   ```

   The AI will offer three options.  
   ![AI Chat offering three label adjustment options](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/e4f7.png)

2. Choose **Option 2**. After refreshing the preview, notice that the table column headers still show raw technical names (customer_ID, status_code, urgency_co...).  
   ![Incidents table with raw column headers highlighted](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/7556.png)

3. Take a screenshot of the current state and paste it into AI Chat with the following message:

   ```
   Make the table columns more readable.
   ```

   ![AI Chat with pasted screenshot and prompt](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/a690.png)

4. The AI will update the annotations to use human-readable labels. Review the changes and click **Keep**.  
   ![AI Chat annotation update response with Keep](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/60b8.png)

5. Refresh the preview. You may notice side effects: the **Customer** column is empty and the **Status** column shows colored icons instead of readable text.  
   ![Incidents list with blank Customer column](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/1a89.png)

6. Take a new screenshot and paste it into AI Chat, asking the AI to remove the icons from the Status column and investigate why the Customer column has no values.  
   ![AI Chat prompt to fix column issues](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/f8a7.png)

7. Verify the preview: the **Customer** column now shows customer IDs and the **Status** column displays readable text labels without icons.  
   ![Incidents list with fixed column values](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/b256.png)

8. Click **Keep** to save the changes.  
   ![AI Chat explanation with Keep button highlighted](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/67f.png)

---

## 3. Add Change Tracking

1. Ask the AI assistant to add change tracking:

   ```
   Add Change Tracking to incidents.
   ```

   When prompted, click **Allow** to run the bash command to install the change tracking plugin.  
   ![AI Chat showing bash Allow confirmation prompt](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/d7af.png)

2. Refresh the preview and open any incident record. A new **Change History** tab will appear. The table will be empty until changes are made.  
   ![Incident detail page with Change History tab](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/8013.png)

3. To test change tracking, first add an edit capability to the incident page. Take a screenshot of the incident detail page and ask the AI assistant:

   ```
   Add edit action on this page.
   ```

   ![Incident detail page without Edit button](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/ae86.png)

4. Review the proposed changes to annotations.cds, then click **Keep** to apply them.  
   ![AI Chat with annotation changes and Keep](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/97fc.png)

5. Refresh the preview. A new **Edit** button will appear on the incident detail page.  
   ![Incident detail page with Edit button](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/4404.png)

6. Click **Edit**, change the **Urgency** field of the record (select from the available values), and click **Save**.  
   ![Edit mode with urgency code selector dialog](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/7d37.png)

7. Switch to the **Change History** tab. The field changes you just made are now recorded, showing the old and new values.  
   ![Change History tab showing recorded field updates](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/a5ea.png)

---

## 4. Enhance the Incidents Table with a Progress Indicator

1. Ask the AI assistant to add a visual progress column using the [MicroProcessFlow](https://ui5.sap.com/#/entity/sap.suite.ui.commons.MicroProcessFlow/sample/sap.suite.ui.commons.sample.MicroProcessFlow) control:

   ```
   Add a new Progress column in the incidents table. Show the progress with MicroProcessFlow based on the status value (from N to C).
   ```

2. The AI will create a new XML fragment (**ProgressColumn.fragment.xml**) and a formatter (**ProgressFormatter.js**), and will update **manifest.json** and **i18n.properties**. Click **Keep** to apply the changes.  
   ![AI Chat showing Progress column files created](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/553f.png)

3. Refresh the preview page. If a technical error appears (as shown), take a screenshot and paste it into AI Chat. The AI will diagnose and fix the issue.  
   ![Technical error in MicroProcessFlow fragment](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/ae6b.png)  
   ![AI Chat fixing MicroProcessFlow aggregation error](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/3cb5.png)

4. After clicking **Keep** in the AI Chat, the completed incidents table displays the **Progress** column with MicroProcessFlow indicators showing each incident's status.  
   ![Completed incidents table with Progress column](vx_assets/792f10cd-51c8-4cf1-8c14-dce98fc68e7d/3226.png)

---

**Summary:** You have created a Fiori Elements UI, tuned it with AI Chat, added change tracking, and enhanced the incidents table with a MicroProcessFlow progress indicator.
