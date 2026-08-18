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
In the following steps, you will add the deployed HTML5 application to a site created in SAP Build Work Zone, standard edition.

### Prerequisites

We have already performed the following steps in the SAP BTP cockpit for you:
- Added an entitlement to SAP Build Work Zone, standard edition.
- Created a subscription to SAP Build Work Zone, standard edition.
- Assigned the `Launchpad_Admin` role collection.

### Check Setup with AI Chat
1. Paste the following prompt into AI Chat:

   ```
   Make the application be accessible by Work Zone.
   ```

   The AI updates `webapp/manifest.json` with the required `crossNavigation` inbound settings and provides step-by-step instructions for completing the Work Zone setup in the BTP Cockpit.

   ![AI Chat Work Zone manifest.json changes and setup instructions](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/7ceb.png)



  
### Check the running service and UI after deplyomemnt

Navigate to Instances and Subscriptions and launch SAP Build Work Zone, standard edition:

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/325313981703135.png)

From the activity bar, click the **Channel Manager** icon.<br>
For the **HTML5 Apps** channel, click the **Update content** icon.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/80730659011112.png)

The deployed application is updated in the **HTML5 Apps** channel.

From the activity bar, click the **Content Manager** icon.<br>
Click **Content Explorer**, and then click the **HTML5 Apps** tile.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/35854450976522.png)

Click **HTML5 Apps** to browse the applications

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/499102567118373.png)

Search for the **incidentmanagementXXX** application where **XXX** corresponds to your project suffix.

Verify that the **ID** column ends with **XXX.Incidents**.<br>
Select the checkbox for your application.<br>
Click **Add**.

The application is added to your **HTML5 Apps** content.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/261654492923856.png)

Go back to the **Content Manager**.<br>
Click **Create > Group**.


![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/158074159514134.png)

The **New Group** editor opens.

In the **Title** field, enter **Incident Management XXX**, where **XXX** corresponds to your project suffix.<br>
In the **All Apps** list, search for the **incidentmanagementXXX** app.<br>
Use the toggle in the **Assignment Status** column on the right to assign the application to the group.<br>
Click **Save**.

A group is added to your content.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/45431614543339.png)

Go back to **Content Manager**.<br>
Search for the **Everyone** role.<br>
Click on the **Everyone** role. A new editor opens.<br>

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/594914367751002.png)

Click **Edit**.<br>
Search for the **incidentmanagementXXX** app, where **XXX** corresponds to your project suffix.<br>
Use the toggle in the **Assignment Status** column on the right to assign the application to **Everyone**.<br>
Click **Save**.

The application can now be viewed by everyone.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/216750681607498.png)

From the activity bar, click the **Site Directory** icon, and click the **+ Create Site** button.<br>

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/277314441893079.png)


Name the site (i.e. **Adoption Lab**).

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/210914585329309.png)

Click the **Go to site** icon. 

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/110473747302976.png)

Click the **Incident Management XXX** tile, where XXX corresponds to your project suffix.
Your application is launched in a site.

![](vx_assets/927186e6-bf80-4ff2-9a0f-fbfae8ceabf5/567833970879728.png)





## Summary

You have integrated your deployed application to Work Zone.



---

**Summary:** You have added role-based authorization to your CAP application and integrated it with SAP Build Work Zone.
