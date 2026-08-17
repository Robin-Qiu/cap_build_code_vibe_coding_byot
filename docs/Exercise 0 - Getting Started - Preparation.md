# Getting Started - Preparation

---

Let's start the exercise and check if everything is ready to go.
Please make sure you have completed all the necessary prerequisites listed below. If not, please raise your voice so that we can assist you early in the session.

## 1. Prerequisites

Please keep the following links and resources available:

1. Make sure you have access to a browser, preferably Google Chrome.
2. Log on to the **SAP Build** Development Lobby.  
   ![SAP Build Lobby welcome screen with Quick Start tiles](vx_images/317064936785258.png)

3. If you are sharing the same SAP BTP account with other participants, using different names and identifiers is important to avoid clashes. Please use a reference to your **XXX** number and make sure you remember it well.

## 2. Hands-on Architecture

The following diagram illustrates the overall architecture for this hands-on exercise. The CAP application (Incident Management, NodeJS) runs on **Cloud Foundry Runtime** within SAP BTP, is developed using **SAP Build Code**, and connects to **SAP S/4HANA Cloud** via a Destination. It also uses **PostgreSQL** for data storage, **SAP Digital Assistant Service**, and an **Event Broker** for event-driven integration.

1. Please subscribe to the required BTP services before starting the hands-on exercises: [Setup Guide](https://dam.sap.com/mac/u/a/C5HSPyJ.htm?rc=10&doi=SAP1080426)

![CAP app architecture with BTP and S/4HANA Cloud](vx_images/321754508635412.png)

## 3. Import the S/4HANA Cloud Integration Destination

> Download the sample destination file for S/4HANA Cloud: [S4HC](https://robin-qiu.github.io/SAP-BTP-Process-Automation---Workflow---Bring-Your-Own-Tenant/vx_attachments/154271525142569/S4HC ':include')

1. Import the destination into your BTP subaccount by navigating to **Connectivity** > **Destinations** and clicking **Import Destination**.  
   ![BTP Destinations page with Import Destination highlighted](vx_images/76056794022621.png)

2. The **User** and **Password** credentials for the `ADOPTION_LAB_API_BUSINESS_PARTNER` destination will be supplied during the adoption lab hands-on session.  
   ![Destination Configuration User and Password fields highlighted](vx_images/305616256262898.png)
