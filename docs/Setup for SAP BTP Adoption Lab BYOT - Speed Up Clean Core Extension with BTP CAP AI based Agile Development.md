<div class="draftWatermark"></div>

#  BTP Tenant Setup  

###### *SAP BAIP Adoption Lab BYOT - Clean Core Extension Development with SAP Build Code *

---

# Setup SAP Build Code in SAP BTP
<!-- description --> SAP Build Code provides generative AI-based code development with Joule copilot, optimized for Java and JavaScript application development. It offers a turn-key environment for coding, testing, integrations, and application lifecycle management.

Perform these preparatory steps to set up your system for creating your business applications in SAP Build Code.



### Run the SAP Build Code Booster

>**Note** This tutorial assumes that you are using a standard SAP BTP account. If you are using a free trial account, some steps might be different.

1. Access your **BTP global account**.



2. In the navigation pane, click **Boosters**. 

![](vx_images/444780737080953.png)
    
3. Search for **SAP Build Code** and click Start
   
![](vx_images/446792966156298.png)

    >There is a booster for each of the SAP Build Code service plans. Make sure to select the one relevant to the plan you want to work in.
    
4. Open the booster to see the overview, components, and additional resources, and click **Start**.

![](vx_images/210903527088119.png)

    The booster checks for required authorizations, compatible providers, and regions, as prerequisites for successful execution.

4. Then it will check the prerequisites to run the booster and click **Next Step** 

![](vx_images/223636313410301.png)

4. You can **Create Subaccount** or **Select Subaccount**

![](vx_images/284816254047169.png)

4. Make sure these services are selected:  **SAP Build Code**, **Cloud Foundry Environment**, **Cloud Logging**, **SAP Build Work Zone, standard edtion**, **SAP Business Application Studio**

![](vx_images/283143026486713.png)


5. Select the Custom Identity Provider for Platform Users and Applications. You can add more users as Administrator or Developer.

![](vx_images/265004441521560.png)


5. Review the configurations and click **Finish** to run the booster.
![](vx_images/160105940024711.png)

5. It may take several minutes to complete the setup process.

![](vx_images/472565784043746.png)

5. After running the booster, in the popup window, click **Navigate to Subaccount**.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/b053.png)


### Verify Subscription
1. From the navigation pane, select **Services** > **Instances and Subscriptions**.
   
![](vx_images/363271831953423.png)

2. Make sure you are subscribed to SAP Business Application Studio and to SAP Build Code. 
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/59ff.png)

3. Click **SAP Build Code**.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/2242.png)
  
3. Choose the application Identity Provider that you selected in **Custom Identity Provider for Applications** step.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/31e1.png)


  The SAP Build lobby opens.

![](vx_images/205261520866075.png)



---

# Setup SAP Build Work Zone, standard edition

## Subscribe to the services

Before you can access and use the SAP Build Work Zone, standard edition services, you first need to subscribe to them.

All SAP BTP services come with role collections, including administrative permissions which must be assigned to our users. In the case of SAP Build Work Zone we will need to assigned to the `Launchpad_Admin` role. In this step, you'll assign yourself to this role so that you can access the service and carry out administrative tasks.

4. Select **Security > Role Collections** from the side menu.

![](vx_images/77273390826818.png)
    
Here we can either use the search field and start typing Launchpad to find the `Launchpad_Admin` role collection or we can simply select it from the list. 
    
![](vx_images/55892689667477.png)
    
 Click on the line item (or the arrow at the end of the line item) to expand the role collection details pane.

 ![](vx_images/248693960116889.png)

Here we see more detail about the role collection: the roles that the collection includes, the users who have been assigned to the role collection and any user groups and attribute mappings that have been created foe this role collection.
Click the **Edit** button at the top of the panel (see image above). 

5. Here you are playing the role of the subaccount administrator. Under the **Users** tab, enter your email in both the **ID** and the **E-Mail** fields. In the **Identity Provider** dropdown choose the IAS tenant where trust has been established for the subaccount. In our case it is **Custom IAS tenant**. Then click the **Save** button at the top of the screen.

![](vx_images/278002085692515.png)

 We have now assigned the `Launchpad_Admin` role collection to our workshop user and you can access SAP Build Work Zone, standard edition and carry out all your admin tasks.
 Let's access the application.

6. From the side panel, click Services and then **Instances and Subscriptions**.
Under the **Subscriptions** tab we can see the subscription to SAP Build Work Zone standard edition that we created earlier. We can now either click the available link **SAP Build Work Zone, standard edition** or if we enter the details view, we can also click **Go to Application** button on the right.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/5312.png)


7. The service opens with the Site Directory in focus.
```
Note: The Foundation plan is designed for a single default site (typically called "My Home"), not for creating multiple custom sites.
```
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/4083.png)

> ℹ️ Note: It may take a few minutes for the admin role assignment to take effect.  If you get an **Access Denied** error, please try to access the admin environment in an anonymous window or logout and login again.

🎉 **Congrats** - you have finished this exercise! You have now created a subscription to SAP Build Work Zone, standard edition, assigned yourself the administrator role and are now ready to create your first site. 


---


# Assign SAP HANA Schemas & HDI Containers entitlement to your subaccount on SAP BTP

To use the SAP HANA Schemas & HDI Containers service in your global account, you need to first assign the service and the relevant plans to your global account and then manage the required entitlements.

### Prerequisites
* You should have subscribed SAP HANA Cloud in another subaccount under your global account. 
> Note: If you do not have SAP HANA Cloud subscription, please refer to this[SAP HANA Cloud tutorial](https://developers.sap.com/tutorials/hana-cloud-deploying/#step-2).
* You have access to SAP HANA Cloud.


### Configuration in Cockpit

1. Navigate to your global account.
2. Choose Entitlements  Subaccount Assignments from the left hand-side navigation.
3. At the top of the page, select all the subaccounts for which you would like to configure or display entitlements.
4. Choose Go to apply the filter.

You can view a table for each of the subaccounts you selected, that displays the current entitlement and quota assignments.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/96a7.png)

5. If you cannot find SAP HANA Schemas & HDI Containers, please choose Configure Entitlements to start editing entitlements for a particular subaccount.
6. You can now edit the entitlements table:
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/b913.png)
7. Choose Save to save and exit edit mode.
For the development plan, you can assign a limit on number of instances created in a subaccount by specifying a limit. After the entitlements are made, the SAP HANA Schemas & HDI Containers service will be enabled in your cloud foundry Org.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/eef4.png)

### Map your SAP HANA Cloud service instance to your Cloud Foundry organization

1. Go to SAP HANA Cloud Central. If you’ve closed it, open it again by following these steps:

* In your SAP BTP subaccount, navigate to **Services** → **Instances and Subscriptions**.
* Choose **SAP HANA Cloud**. You’re redirected to SAP HANA Cloud multi-environment administration tools. Sign in with your SAP BTP cockpit username/e-mail if necessary.
2. For the incident-management instance, choose **Manage Configuration**.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/d725.png)

3. Select the Instance Mapping tab and choose Add Mapping.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/d20f.png)

4. Choose Cloud Foundry from the dropdown under Environment Type.

5. Under Environment Instance ID, paste the GUID of your Cloud Foundry organization. Here’s how to find it:

* Open a new terminal in SAP Business Application Studio and log in with *cf login*.
* Run the command *cf org &lt;Your-Cloud-Foundry-Org&gt; --guid*. You get the GUID of your Cloud Foundry organization in response.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/4e9f.png)

> If you only specify the organization GUID, the instance is mapped to all spaces in that organization.

6. Choose Review and Save and then choose Save Changes in the popup.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/7074.png)
You’ve mapped your SAP HANA Cloud service instance to your Cloud Foundry organization.

> For more information, see [Map an SAP HANA Database to another Environment Context](https://help.sap.com/docs/hana-cloud/sap-hana-cloud-administration-guide/map-sap-hana-database-to-another-environment-context) to add a new Cloud foundry mapping.



# Setup SAP AI Core

1. Navigate to the **Boosters** in the global account cockpit and search for **Set Up Account for SAP AI Core**

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/af6c.png)

2. Click **Start** to configure the parameters

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/44f.png)

3. The booster will check the prerequistes.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/10e4.png)

4. You can choose to create a new subaccount or use existing subaccount to subscribe the AI Core service.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/8cef.png)

5. Please make sure your service plan is **extended** 

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/940.png)

6. Review the configuration and click **Finish** to run the booster.
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/94eb.png)

7. It may take serveral minutes to complete the setup.

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/dc1b.png)

8. Once the booster complete, you can **Navigate to Subaccount**
![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/dd93.png)

9. You will find one new created SAP AI Core instance with one key

![](vx_assets/ec331abb-abc6-4882-b01e-169f4eb52516/f8d2.png)

---

Congatulations! You have finished all pre-requisite setup for the CAP adoptoin lab.