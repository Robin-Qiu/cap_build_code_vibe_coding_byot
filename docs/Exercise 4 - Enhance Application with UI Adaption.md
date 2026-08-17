<div class="draftWatermark"></div>

# Exercise 4 - Enhance Application with UI Adaptation

---

In this exercise, you will add a Conversations section to the Incident object page, enable PDF attachments, and then deploy the application to SAP BTP.

---

## 1. Add Conversations Section on the Incident Object Page

1. If the Conversations section is not visible on the Incident object page, take a screenshot and paste it into AI Chat with the following prompt:

   ```
   Add the Conversations table list on incident object page.
   ```

   The AI will analyze the workspace and update `annotations.cds` to add a `UI.ReferenceFacet` and `UI.LineItem` annotation for Conversations.  
   ![AI Chat adding Conversations table annotations](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/aadb.png)

2. Refresh the preview page to verify the change. The Conversations table should now appear on the Incident object page.  
   ![Incident page preview showing Conversations table](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/5c74.png)

3. Ask the AI assistant to add navigation from the Conversations table rows to the individual Conversation object page:

   ```
   Add conversation object page and navigate it from incident page.
   ```

   Each row in the Conversations table will now show a navigation arrow (>) to open the Conversation detail page.  
   ![Conversations table rows with navigation arrows](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/7cb5.png)

---

## 2. Add PDF Attachment

1. Ask the AI assistant to add an attachment field to the Conversations entity:

   ```
   Add a new "attachment" field to Conversations and this field will be used to store PDF file.
   ```

   The AI will update `schema.cds` to add an `attachment: LargeBinary` field annotated with `@Core.MediaType`, along with `attachmentMediaType` and `attachmentFileName` helper fields.  
   ![AI Chat adding attachment LargeBinary field to schema](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/7c38.png)

2. Click the **View Settings** icon (gear icon) in the Conversations table toolbar to open the column visibility dialog, then check the **Attachment** column to make it visible.  
   ![View Settings dialog with Attachment column selected](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/53cf.png)

3. Ask the AI assistant to add upload and preview actions for the PDF:

   ```
   Add a PDF upload action and preview action on conversation page.
   ```

   The Conversation object page will now show an **Attachment** section with a PDF Attachment field and a **Preview PDF** action button.  
   ![Conversation page with Attachment section and Preview PDF](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/3ff6.png)

4. Open a conversation record in edit mode, upload a PDF file in the **Attachment** section, and click **Apply** to save the change.  
   ![Edit form with PDF file uploaded in Attachment section](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/236e.png)  
   ![Conversation edit form with Apply button highlighted](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/eb07.png)

5. If an error appears in the browser Developer Tools console after clicking **Preview PDF**, take a screenshot and paste it into AI Chat. The AI assistant will diagnose and fix the issue.  
   ![Browser console showing TypeError in Preview PDF action](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/84a7.png)  
   ![AI Chat fixing Preview PDF TypeError in extension file](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/c188.png)

6. Click the **Preview PDF** button to view the uploaded file.  
   ![Conversation page with Preview PDF button highlighted](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/a76a.png)  
   The PDF will open in a new browser tab.  
   ![SAP TechEd PDF opened in new browser tab](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/3f52.png)

7. Ask the AI assistant to embed the PDF preview as a dialog instead of opening a new tab:

   ```
   Change the PDF preview as the embedded fragment.
   ```

   The PDF will now open in an embedded **PDF Preview** dialog with **Open in New Tab** and **Close** buttons.  
   ![PDF Preview embedded dialog over conversation page](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/b6c6.png)

---

## 3. Deploy the Application

1. Right-click on the activity bar (left sidebar) and verify that **Cloud Foundry** is checked in the context menu to ensure the Cloud Foundry panel is visible.  
   ![Activity bar context menu with Cloud Foundry checked](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/11da.png)

2. Click the **Cloud Foundry** icon on the activity bar to open the Cloud Foundry panel.  
   ![Cloud Foundry panel showing Default no targets state](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/9514.png)

3. Click the **Login required** button in the Cloud Foundry panel to open the **Cloud Foundry Sign In and Targets** form. Enter your Cloud Foundry API endpoint, select **SSO Passcode** as the authentication method, generate a passcode, and click **Sign in**.  
   ![Cloud Foundry Sign In form with SSO Passcode](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/ccad.png)

4. After signing in successfully, select your **Cloud Foundry Organization** and **Cloud Foundry Space** from the dropdown menus, then click **Apply**.  
   ![Cloud Foundry Target org and space selection form](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/85a6.png)

5. Ask the AI assistant to deploy the application. Allow all bash commands when prompted.

   ```
   Deploy application.
   ```

   The AI will execute the deployment steps and display a Todos list showing progress. If any errors occur, the AI assistant will attempt to fix them automatically.  
   ![AI deployment Todos list with cds up in progress](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/b146.png)  
   ![AI Chat showing completed deployment summary](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/a67a.png)

6. In the **BTP Cockpit**, navigate to **Services > Instances and Subscriptions** to verify the deployed service instances.  
   ![BTP Cockpit deployed service instances highlighted](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/132a.png)

7. Navigate to **HTML5 Applications** in the left menu and click the deployed application to open it.  
   ![BTP Cockpit HTML5 Applications showing incidents000 app](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/fa4c.png)  
   You can now view and modify records in the live application.  
   ![Live deployed incident page with Conversations table](vx_assets/0d402e64-dfc2-41e4-922f-b98f44725d3a/3345.png)

---

**Summary:** You have added a Conversations section, enabled PDF attachments with upload and preview, and successfully deployed the application to SAP BTP.
