<div class="draftWatermark"></div>

# Exercise 5 - Implement Roles and Authorization, and Integrate with Work Zone

---

In this exercise, you will add role-based access control to your CAP application and then integrate it with SAP Build Work Zone.

You will learn:

- How to add role restrictions to entities
- How to deploy the updated application with new roles
- How to verify authorization enforcement in the running application

---

## 1. Add CAP Role Restrictions to Entities

1. Paste the following prompt into AI Chat:

   ```
   Add 2 roles: "Incident Viewer" which just has read-only access, "Incident Manager" which has edit access.
   ```

   The AI adds the two roles by updating `incidents-service.cds` and `xs-security.json`, then presents a summary of the changes with **Keep** and **Undo** options.

   ![AI Chat roles added to CDS and security files](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/bb10.png)

2. Ask the AI assistant to redeploy the application with the new roles. The AI builds the MTA archive and deploys it to Cloud Foundry, then confirms that deployment completed successfully.

   ![AI Chat MTA redeployment completed successfully](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/d7f1.png)

3. In the BTP Cockpit, navigate to **Security** > **Role Collections**. You will find the 2 newly created role collections — **IncidentManager** (edit access) and **IncidentViewer** (read-only) — listed among the existing collections.

   ![BTP Cockpit Role Collections with IncidentManager and IncidentViewer](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/f834.png)

4. Open the deployed application without an authorized role collection assigned to your user. Notice that the application shows a **Forbidden** error, confirming that authorization is now enforced.

   ![Incident detail page showing Forbidden error dialog](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/ce45.png)

---

## 2. Integrate with SAP Build Work Zone

1. Paste the following prompt into AI Chat:

   > Make the application be accessible by Work Zone.

   The AI updates `webapp/manifest.json` with the required `crossNavigation` inbound settings and provides step-by-step instructions for completing the Work Zone setup in the BTP Cockpit.

   ![AI Chat Work Zone manifest.json changes and setup instructions](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/7ceb.png)

2. Open **SAP Build Work Zone**. The **Site Directory** opens, showing that there are no sites yet.

   ![SAP Build Work Zone Site Directory with no sites](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/2e32.png)

3. Open **Channel Manager** and click the **Refresh** icon (circular arrow) in the **Actions** column for the **HTML5 Apps** channel to update it with the newly deployed application.

   ![Channel Manager HTML5 Apps channel Refresh button highlighted](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/8d98.png)




---

**Summary:** You have added role-based authorization to your CAP application and integrated it with SAP Build Work Zone.
