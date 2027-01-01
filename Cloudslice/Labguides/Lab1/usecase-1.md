# Use Case 1 - Build a retail operations data agent with Microsoft Fabric IQ

**Session length:** about 75 minutes (instructor-led, hands-on)

## Introduction

Modern data platforms need a **business-centric semantic layer**: a shared model that describes the business in its own terms and works the same way across data sources. The **Ontology (preview)** item in **Microsoft Fabric IQ** provides this layer. In an ontology, you define **entity types** (business concepts such as stores, products, and shipments), their **properties**, the **relationships** between them, and business **rules**, and then bind them to real data in OneLake.

Once the ontology is in place, people and AI agents can ask questions in **natural language** without knowing the underlying tables or joins.

## Scenario

**Caldova Pharmaceuticals** is a fictional pharmaceutical company that runs pharmacy stores in cities such as Seattle, Portland, and San Francisco. Along with medicines, the stores sell everyday health, household, and food items, including frozen products that must stay at the right temperature. Regional distribution centers restock the stores, and sensors track the temperature of every refrigeration unit.

One morning, the operations team learns that a freezer in the Seattle store has been running warm. The store manager needs to know which products are affected, whether there is enough stock, and when the next delivery arrives. The answers exist, but stock and shipment records are in one system and freezer readings are in another. By the time an analyst combines them, products may be spoiled and shelves may be empty.

Caldova faces three main problems:

- Store, stock, shipment, and freezer data are not connected.
- Teams use different meanings for terms such as *high-priority* and *at risk*.
- The operations team depends on data engineers for every new question.

As a Caldova data engineer, you solve this with Microsoft Fabric. You bring the data into a lakehouse and an eventhouse, connect it in an ontology named **RetailSalesOntology**, and publish a data agent named **Caldova Ops Agent**. The operations team can then ask in plain English which stores need help first, why, and when the next shipment arrives.

## Architecture

Caldova's business data is loaded into a lakehouse, and its freezer telemetry into an eventhouse. The ontology connects both and adds business meaning. Data engineers use the **Ontology agent** to build and check the model, and the operations team asks questions through the **Fabric data agent**.

![Architecture diagram: Caldova business data and freezer telemetry flow into a lakehouse and an eventhouse, then into the Fabric IQ ontology, which supports the Ontology agent and the Caldova Ops Agent](./media/Caldova_Architecture_Diagram.png)

## Objectives

After completing this session, you will be able to:

- Prepare a lakehouse and an eventhouse as data sources for an ontology

- Create an **Ontology (preview)** item, define entity types (including an inherited entity type), and bind them to lakehouse and eventhouse data

- Create relationship types that represent business processes

- Enrich the ontology with metadata and business rules, and save a version

- Explore the ontology with canvas views and instances, and materialize a **graph** to run a path query

- Answer a cross-domain question with the **Ontology agent**

- Create a **Fabric data agent** that uses the ontology as context, and test it with business questions

The **Optional extensions** at the end (Sale entity type from a semantic model, namespaces) are for participants who finish early or want to continue after the session.

## What you build

| Entity type             | Inherits from | Data source                                            |
|-------------------------|---------------|--------------------------------------------------------|
| Store                   |               | IQ_Lakehouse \> dimlocations                           |
| Product                 |               | IQ_Lakehouse \> dimproducts                            |
| Frozen Product          | Product       | IQ_Lakehouse \> dimproducts                            |
| Inventory               |               | IQ_Lakehouse \> fact_inventory_positions               |
| Shipment                |               | IQ_Lakehouse \> factshipments                          |
| Refrigeration Unit      |               | IQ_Lakehouse \> dim_refrigeration_units                |
| Refrigeration Telemetry |               | TelemetryDataEH \> RefrigerationTelemetry (eventhouse) |

| Relationship type   | Origin entity type (property) | Target entity type (property)    |
|---------------------|-------------------------------|----------------------------------|
| operates            | Store (LocationId)            | Refrigeration Unit (StoreId)     |
| stockedAt           | Inventory (StoreId)           | Store (LocationId)               |
| stockedAtProduct    | Product (ProductId)           | Inventory (ProductId)            |
| deliversTo          | Shipment (ToStoreId)          | Store (LocationId)               |
| contains            | Shipment (ProductId)          | Product (ProductId)              |
| hasTelemetryReading | Refrigeration Unit (UnitId)   | Refrigeration Telemetry (UnitId) |

## Prerequisites

- A workspace on a **Microsoft Fabric-enabled capacity** (F2 or higher, which the Fabric data agent requires).

- A Fabric administrator has enabled the tenant settings **Users can create Fabric items**, **Users can create ontology (preview) items**, the **Copilot and Azure OpenAI** settings required for the Ontology agent, and the **Fabric data agent** tenant settings.

- The lab files in **C:\LabFiles\Lab1** on the lab VM.

**Note:** Ontology, the Ontology agent, and ontology sources in the Fabric data agent are in **preview**. The steps use the labels that appear in the screenshots. If your screen shows slightly different labels, the order of the steps is the same. AI-generated answers can vary between runs and may be incorrect; check important answers against the source data.

**Instructor tip:** Exercise 1 and Exercise 2 have the most clicks. Demo the first entity type (Store) on screen, and then let participants create the rest from the table.

## Exercise 1: Set up the environment

In this exercise, you prepare the two data sources for the ontology: a lakehouse with five tables of static business data, and an eventhouse with streaming refrigeration telemetry.

### Task 1: Create a workspace

1.  Open your browser, go to +++https://app.fabric.microsoft.com/+++, and sign in with the following credentials:

|              |                                                  |
|--------------|--------------------------------------------------|
| **Username** | +++@lab.CloudPortalCredential(User1).Username+++ |
| **Password** | +++@lab.CloudPortalCredential(User1).Password+++ |

2.  On the **Welcome to Fabric** page, select **+ New workspace**.

    ![](./media/image1.png)

3.  In the **Create a workspace** pane, enter +++Fabric IQ Ontology@lab.LabInstance.Id+++ in the **Name** field.

4.  Expand **Advanced**. Under **License mode**, select **Fabric**, and then select **Apply**.

    ![](./media/image2.png)

    **Note:** Wait until the workspace opens. This can take up to a minute.

### Task 2: Create a lakehouse and load five tables

1.  In the workspace, select **+ New item**. In the **New item** pane, search for +++Lakehouse+++, and then select **Lakehouse**.

2.  In the **New Lakehouse** dialog, enter +++IQ_Lakehouse+++ in the **Name** field, clear the **Lakehouse schemas** checkbox, and then select **Create**.

    ![](./media/image3.png)

3.  The lakehouse opens on the **Get data in your lakehouse** page.

    ![](./media/image4.png)

4.  Select the **Upload files** tile.

    ![](./media/image5.png)

5.  In the **Upload files** pane, select the **folder** icon to browse for files.

    ![](./media/image6.png)

6.  In the **Open** dialog, go to **C:\LabFiles\Lab1**. Hold down **Ctrl** and select these five files: **dim_refrigeration_units**, **dimlocations**, **dimproducts**, **fact_inventory_positions**, and **factshipments**. Select **Open**.

> **Important:** This step uploads files from **C:\LabFiles\Lab1** on the VM. If the folder or any of the files are missing, open the +++https://github.com/technofocus-pte/aitrlbflsdepth/tree/main/Labfiles+++ in the VM browser and download the lab files. Copy them to **C:\LabFiles\Lab1**, extracting them first if they download as a .zip file, and then continue with this step.

![](./media/image7.png)

    **Important:** Don’t select **refrigeration_telemetry**. You load that file into the eventhouse in Task 3.

7.  In the **Upload files** pane, verify that the five file names are listed, and then select **Upload**.

    ![](./media/image8.png)

8.  Under **Current uploads**, wait until all five files show a green check mark, and then close the **Upload files** pane by selecting **X**.

    ![](./media/image9.png)

9.  In the **Explorer** pane, select the **Files** folder. Verify that the five CSV files are listed.

    ![](./media/image10.png)

11. Hover over **dimlocations.csv**, select the **…** (More options) icon, and then select **Load to Tables** \> **New table**.

    ![](./media/image11.png)

12. In the **Load file to new table** dialog, keep the table name **dimlocations** and the default settings, and then select **Load**.

    ![](./media/image12.png)

13. Wait until **dimlocations** appears under **Tables** in the **Explorer** pane.

    ![](./media/image13.png)

14. Repeat steps 10 to 12 for **dimproducts.csv**: select **…** \> **Load to Tables** \> **New table**, and then select **Load**.

    ![](./media/image14.png)

    ![](./media/image15.png)

15. Repeat the same steps for **fact_inventory_positions.csv**.

    ![](./media/image16.png)

    ![](./media/image17.png)

16. Repeat the same steps for **factshipments.csv**.

    ![](./media/image18.png)

    ![](./media/image19.png)

17. Repeat the same steps for **dim_refrigeration_units.csv**.

    ![](./media/image20.png)

    ![](./media/image21.png)

18. Expand **Tables** in the **Explorer** pane, and verify that it contains five tables: **dim_refrigeration_units**, **dimlocations**, **dimproducts**, **fact_inventory_positions**, and **factshipments**.

    ![](./media/image22.png)

    **Note:** If you encounter Fabric capacity issues during the lab, pause the Fabric capacity in the Azure portal for about 5 minutes, and then resume it.

### Task 3: Load the telemetry into an eventhouse

1.  In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>**.

    ![](./media/image23.png)

2.  Select **+ New item**. In the **New item** pane, search for +++Eventhouse+++, and then select **Eventhouse**.

    ![](./media/image24.png)

3.  In the **New Eventhouse** dialog, enter +++TelemetryDataEH+++ in the **Eventhouse name** field, and then select **Create**.

    ![](./media/image25.png)

    **Note:** Fabric automatically creates a KQL database with the same name as the eventhouse.

4.  When the eventhouse opens, select the **TelemetryDataEH** KQL database under **KQL databases**. On the ribbon, select **Get data** \> **Local file**.

    ![](./media/image26.png)

5.  In the **Get data** window, under **Select or create a destination table**, select **+ New table**. Enter +++RefrigerationTelemetry+++ as the table name, and then select the **check mark**.

    ![](./media/image27.png)

6.  Under **Add up to 1,000 files**, select **Browse for files**.

    ![](./media/image28.png)

7.  In the **Open** dialog, go to **C:\LabFiles\Lab1**, select **refrigeration_telemetry**, and then select **Open**.

    ![](./media/image29.png)

8.  Verify that **refrigeration_telemetry.csv** is listed with a green check mark, and then select **Next**.

    ![](./media/image30.png)

9.  On the **Inspect the data** page, review the columns (**TelemetryId**, **UnitId**, **Timestamp**, **TemperatureC**, and more), and then select **Finish**.

    ![](./media/image31.png)

10. On the **Summary** page, wait until the status shows **1 blobs: 1 succeeded, 0 failed**, and then select **Close**.

    ![](./media/image32.png)

11. Under **KQL databases** \> **TelemetryDataEH** \> **Tables**, verify that the **RefrigerationTelemetry** table is listed and that the **Data Activity Tracker** shows the ingested rows.

    ![](./media/image33.png)

12. In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>** to return to it.

    ![](./media/image34.png)

**Checkpoint:** Your workspace contains **IQ_Lakehouse** (five tables) and **TelemetryDataEH** (one table).

## Exercise 2: Build the ontology

An **entity type** is a business concept, such as a store. Its **properties** come from the columns of a bound table. A child entity type **inherits** all the properties of its parent. In this exercise, you create the ontology and seven entity types.

### Task 1: Create the ontology

1.  In the workspace, select **+ New item**. In the **New item** pane, search for +++Ontology+++, and then select **Ontology (preview)**.

    ![](./media/image35.png)

2.  In the **New Ontology** dialog, enter +++RetailSalesOntology+++ in the **Name** field, and then select **Create**.

    ![](./media/image36.png)

    **Tip:** Ontology names can contain only letters, numbers, and underscores.

3.  The ontology opens on an empty **Get started** page. In this lab, you build the ontology step by step from the ribbon.

    ![](./media/image37.png)

### Task 2: Create and bind the Store entity type (follow the instructor)

1.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image38.png)

2.  In the **Add entity type** dialog, enter +++Store+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image39.png)

3.  The **Store** entity type appears on the canvas. Select the **…** (More options) icon on the **Store** entity type, and then select **Bind data**.

    ![](./media/image40.png)

4.  On the **Bind data** page, select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image41.png)

5.  In the **OneLake catalog** window, expand **IQ_Lakehouse**, select the **dimlocations** table, and then select **Select**.

    ![](./media/image42.png)

6.  The **dimlocations** table is added as the **Primary** data source. In the left pane, select **Properties**.

    ![](./media/image43.png)

7.  On the **Bind data: Properties** page, review the properties that are created from the table columns (**LocationId**, **LocationType**, **Name**, **Region**, **City**, **PriorityTier**, and more).

    ![](./media/image44.png)

8.  Select **Create**.

    ![](./media/image45.png)

9.  The **Configure** page of **Store** opens and shows the bound properties and their data source.

    ![](./media/image46.png)

10. In the breadcrumb at the top of the page, select **Home** to return to the ontology canvas.

    ![](./media/image47.png)

### Task 3: Create the other six entity types (on your own)

Create the remaining entity types with the same steps as in Task 2. Use this table as a reference:

| Entity type             | Inherits from | Table to bind                                                |
|-------------------------|---------------|--------------------------------------------------------------|
| Product                 |               | IQ_Lakehouse \> dimproducts                                  |
| Frozen Product          | **Product**   | IQ_Lakehouse \> dimproducts                                  |
| Inventory               |               | IQ_Lakehouse \> fact_inventory_positions                     |
| Shipment                |               | IQ_Lakehouse \> factshipments                                |
| Refrigeration Unit      |               | IQ_Lakehouse \> dim_refrigeration_units                      |
| Refrigeration Telemetry |               | TelemetryDataEH \> TelemetryDataEH \> RefrigerationTelemetry |

**Create the Product entity type**

1.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image48.png)

2.  Enter +++Product+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image49.png)

3.  On the **Product** entity type, select **…** \> **Bind data**.

    ![](./media/image50.png)

4.  Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image51.png)

5.  Expand **IQ_Lakehouse**, select **dimproducts**, and then select **Select**.

    ![](./media/image52.png)

6.  In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image53.png)

7.  In the breadcrumb, select **Home**.

    ![](./media/image54.png)

**Create the Frozen Product entity type (inherits from Product)**

8.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image55.png)

9.  Enter +++Frozen Product+++ in the **Entity type name** field. Expand **Additional configuration**, and under **Choose entity to inherit from (optional)**, select **Product**. Keep **Default** under **Choose namespace (optional)**, and then select **Add**.

    ![](./media/image56.png)

    **Important:** Don’t skip the inheritance setting. If you select **Add** without choosing **Product**, Frozen Product isn’t linked to Product. You check this link in Exercise 5.

10. On the **Frozen Product** entity type, select **…** \> **Bind data**.

    ![](./media/image57.png)

11. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image58.png)

12. Expand **IQ_Lakehouse**, select **dimproducts**, and then select **Select**.

    ![](./media/image59.png)

13. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image60.png)

14. In the breadcrumb, select **Home**.

    ![](./media/image61.png)

**Create the Inventory entity type**

15. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image62.png)

16. Enter +++Inventory+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image63.png)

17. On the **Inventory** entity type, select **…** \> **Bind data**.

    ![](./media/image64.png)

18. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image65.png)

19. Expand **IQ_Lakehouse**, select **fact_inventory_positions**, and then select **Select**.

    ![](./media/image66.png)

20. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image67.png)

21. In the breadcrumb, select **Home**.

    ![](./media/image68.png)

**Create the Shipment entity type**

22. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image69.png)

23. Enter +++Shipment+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image70.png)

24. On the **Shipment** entity type, select **…** \> **Bind data**.

    ![](./media/image71.png)

25. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image72.png)

26. Expand **IQ_Lakehouse**, select **factshipments**, and then select **Select**.

    ![](./media/image73.png)

27. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image74.png)

28. In the breadcrumb, select **Home**.

    ![](./media/image75.png)

**Create the Refrigeration Unit entity type**

29. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image76.png)

30. Enter +++Refrigeration Unit+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image77.png)

31. On the **Refrigeration Unit** entity type, select **…** \> **Bind data**.

    ![](./media/image78.png)

32. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image79.png)

33. Expand **IQ_Lakehouse**, select **dim_refrigeration_units**, and then select **Select**.

    ![](./media/image80.png)

34. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image81.png)

**Create the Refrigeration Telemetry entity type (eventhouse)**

35. In the breadcrumb, select **Home**. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image82.png)

36. Enter +++Refrigeration Telemetry+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image83.png)

37. On the **Refrigeration Telemetry** entity type, select **…** \> **Bind data**.

    ![](./media/image84.png)

38. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image85.png)

39. Expand the eventhouse **TelemetryDataEH**, then the KQL database **TelemetryDataEH**, select the **RefrigerationTelemetry** table, and then select **Select**.

    ![](./media/image86.png)

    **Note:** This entity type uses streaming data from the eventhouse, not a lakehouse table.

40. In the left pane, select **Properties**. Review the properties (**TelemetryId**, **UnitId**, **Timestamp**, **TemperatureC**, **HumidityPct**, **DoorOpen**, and **SensorStatus**), and then select **Create**.

    ![](./media/image87.png)

41. In the breadcrumb, select **Home**.

    ![](./media/image88.png)

**Checkpoint:** The **Explorer** pane lists seven entity types under **Entity Types**: **Store**, **Product**, **Frozen Product**, **Inventory**, **Shipment**, **Refrigeration Unit**, and **Refrigeration Telemetry**.

## Exercise 3: Create relationship types (7 min)

A **relationship type** links an origin entity type to a target entity type. For each relationship, you choose one property on each side, and the two properties must hold the same values.

### Task 1: Create the operates relationship (follow the instructor)

1.  In the **Explorer** pane, select **Store**. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image89.png)

2.  In the **Add new relationship** dialog, enter the following details, and then select **Add**:

    - **Name**: +++operates+++

    - **Origin entity type**: **Store**

    - **Target entity type**: **Refrigeration Unit**

    ![](./media/image90.png)

3.  The **operates** relationship appears on the canvas as a line between **Store** and **Refrigeration Unit**.

    ![](./media/image91.png)

4.  On the canvas, select the **operates** label on the line to open the relationship details.

    ![](./media/image92.png)

5.  Under **Origin entity type**, in **Property**, select **LocationId**. Under **Target entity type**, in **Property**, select **StoreId**. Select **Save**.

    ![](./media/image93.png)

    **Note:** This means that the **LocationId** of a store matches the **StoreId** of a refrigeration unit.

6.  When **Successfully updated the relationship type** appears, select **Cancel** to close the relationship details.

    ![](./media/image94.png)

7.  In the breadcrumb, select **Home**.

    ![](./media/image95.png)

### Task 2: Create the other five relationship types (on your own)

Create the remaining relationship types with the same steps as in Task 1. Use this table as a reference:

| Relationship name         | Origin entity type (property) | Target entity type (property)    |
|---------------------------|-------------------------------|----------------------------------|
| +++stockedAt+++           | Inventory (StoreId)           | Store (LocationId)               |
| +++stockedAtProduct+++    | Product (ProductId)           | Inventory (ProductId)            |
| +++deliversTo+++          | Shipment (ToStoreId)          | Store (LocationId)               |
| +++contains+++            | Shipment (ProductId)          | Product (ProductId)              |
| +++hasTelemetryReading+++ | Refrigeration Unit (UnitId)   | Refrigeration Telemetry (UnitId) |

**Create stockedAt (Inventory to Store)**

1.  On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image96.png)

2.  Enter +++stockedAt+++ as the **Name**, select **Inventory** as the **Origin entity type** and **Store** as the **Target entity type**, and then select **Add**.

    ![](./media/image97.png)

3.  On the canvas, select the **stockedAt** label.

    ![](./media/image98.png)

4.  Set the origin **Property** to **StoreId** and the target **Property** to **LocationId**, and then select **Save**.

    ![](./media/image99.png)

5.  When **Successfully updated the relationship type** appears, select **Cancel**.

    ![](./media/image100.png)

6.  In the breadcrumb, select **Home**.

    ![](./media/image101.png)

**Create stockedAtProduct (Product to Inventory)**

7.  On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image102.png)

8.  Enter +++stockedAtProduct+++ as the **Name**, select **Product** as the **Origin entity type** and **Inventory** as the **Target entity type**, and then select **Add**.

    ![](./media/image103.png)

9.  On the canvas, select the **stockedAtProduct** label.

    ![](./media/image104.png)

10. Set the origin **Property** to **ProductId** and the target **Property** to **ProductId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image105.png)

**Create deliversTo (Shipment to Store)**

11. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image106.png)

12. Enter +++deliversTo+++ as the **Name**, select **Shipment** as the **Origin entity type** and **Store** as the **Target entity type**, and then select **Add**.

    ![](./media/image107.png)

13. On the canvas, select the **deliversTo** label.

    ![](./media/image108.png)

14. Set the origin **Property** to **ToStoreId** and the target **Property** to **LocationId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image109.png)

**Create contains (Shipment to Product)**

15. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image110.png)

16. Enter +++contains+++ as the **Name**, select **Shipment** as the **Origin entity type** and **Product** as the **Target entity type**, and then select **Add**.

    ![](./media/image111.png)

17. On the canvas, select the **contains** label.

    ![](./media/image112.png)

18. Set the origin **Property** to **ProductId** and the target **Property** to **ProductId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

**Create hasTelemetryReading (Refrigeration Unit to Refrigeration Telemetry)**

19. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image113.png)

20. Enter +++hasTelemetryReading+++ as the **Name**, select **Refrigeration Unit** as the **Origin entity type** and **Refrigeration Telemetry** as the **Target entity type**, and then select **Add**.

    ![](./media/image114.png)

21. On the canvas, select the **hasTelemetryReading** label.

    ![](./media/image115.png)

22. Set the origin **Property** to **UnitId** and the target **Property** to **UnitId**, and then select **Save**.

    ![](./media/image116.png)

23. When **Successfully updated the relationship type** appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image117.png)

**Important:** Select the properties exactly as listed. If the two properties hold different values, the relationship is created but finds no matches. Relationship names must be unique, which is why the Product-to-Inventory relationship is named **stockedAtProduct**.

**Checkpoint:** The canvas shows six relationships that connect the seven entity types.

## Exercise 4: Add business context (9 min)

Metadata and rules tell AI agents what your data *means*: which locations are stores, what “low availability” means, and when a freezer has a problem. In this exercise, you add descriptions and business rules, and then save a version of the ontology.

### Task 1: Add descriptions to entity types

1.  In the **Explorer** pane, select **Store**. On the **Home** ribbon, select **View Entity Type details**.

    ![](./media/image118.png)

2.  On the **Configure** page, scroll down to the **Metadata** section, and then select **Edit**.

    ![](./media/image119.png)

3.  In the **Metadata** dialog, enter the following text in the **Description** field, and then select **Update**:

    +++Filtered locations binding where LocationType = STORE; priorityDefinition=Tier 1 stores require same-day response.+++

    ![](./media/image120.png)

4.  Verify that the description appears in the **Metadata** section, and then select **Home** in the breadcrumb.

    ![](./media/image121.png)

5.  In the **Explorer** pane, select **Frozen Product**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image122.png)

6.  In the **Metadata** section, select **Edit**. In the **Description** field, enter +++Filtered items binding where StorageClass = FROZEN.+++, and then select **Update**. Select **Home** in the breadcrumb.

    ![](./media/image123.png)

7.  In the **Explorer** pane, select **Inventory**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image124.png)

8.  In the **Metadata** section, select **Edit**.

    ![](./media/image125.png)

9.  In the **Metadata** dialog, under **Additional metadata**, select **+ Add** and add the following two key-value pairs. Then select **Update**.

| Key                             | Value                                                                                                                                                                                                               |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| +++On-Shelf Availability %+++   | +++On-shelf availability percentage is calculated by dividing the total ShelfAvailableUnits by the total ShelfCapacityUnits. If total ShelfCapacityUnits is zero, the result is blank to avoid division by zero.+++ |
| +++Low On-Shelf Availability+++ | +++On-Shelf Availability % less than 95+++                                                                                                                                                                          |

![](./media/image126.png)

10. Verify that both entries appear under **Additional metadata**, and then select **Home** in the breadcrumb.

    ![](./media/image127.png)

### Task 2: Add descriptions to two properties

A **property description** explains what the values in one column mean. You add descriptions to two properties:

| Entity type             | Property        | Description                          |
|-------------------------|-----------------|--------------------------------------|
| Refrigeration Telemetry | TemperatureC    | +++Temperature in Celsius+++         |
| Inventory               | InventoryStatus | +++0 is AT_RISK and 1 is HEALTHY.+++ |

**TemperatureC on Refrigeration Telemetry**

1.  In the **Explorer** pane, select **Refrigeration Telemetry**. On the canvas, select **…** on the entity type, and then select **Bind data**.

    ![](./media/image128.png)

2.  In the left pane, select **Properties**. In the **TemperatureC** row, select **Metadata**.

    ![](./media/image129.png)

    **Important:** Make sure that you select **Metadata** in the **TemperatureC** row. The screenshot highlights a different row.

3.  In the **Edit metadata for TemperatureC property** dialog, enter +++Temperature in Celsius+++ in the **Description** field, and then select **Update**.

    ![](./media/image130.png)

4.  Select **Save**. When **Entity type updated successfully** appears, select **Cancel**.

    ![](./media/image131.png)

**InventoryStatus on Inventory**

5.  In the **Explorer** pane, select **Inventory**. On the canvas, select **…** on the entity type, and then select **Bind data**.

    ![](./media/image132.png)

6.  In the left pane, select **Properties**. Scroll down to the **InventoryStatus** row, and then select **Metadata**.

    ![](./media/image133.png)

7.  In the **Edit metadata for InventoryStatus property** dialog, enter +++0 is AT_RISK and 1 is HEALTHY.+++ in the **Description** field, and then select **Update**.

    ![](./media/image134.png)

8.  Select **Save**. When **Entity type updated successfully** appears, select **Cancel**.

    ![](./media/image135.png)

**Why this matters:** Without these descriptions, an agent sees only a number in **InventoryStatus** and doesn’t know which value means “at risk”. With them, it can answer questions such as “Which inventory positions are at risk?” correctly.

### Task 3: Add business rules

**Rules** describe business logic in natural language. You link each rule to the entity types it applies to, so agents can find the rule and use it to ground their answers.

1.  Select **Home** in the breadcrumb. In the **Explorer** pane, under **Overview**, select **Rules**.

    ![](./media/image136.png)

2.  On the **Business rules** page, select **+ Create rule**.

    ![](./media/image137.png)

3.  On the **New rule** page, enter the following details:

    - **Name**: +++Cold-chain exception+++

    - **Definition**: +++A frozen product has a cold-chain exception when the temperature of the refrigeration unit storing it remains above the product’s maximum storage temperature for more than 20 minutes.+++

4.  Next to **Linked ontology elements**, select **+ Add**, select **Refrigeration Unit** and **Frozen Product**, and confirm. Then select **Create**.

    ![](./media/image138.png)

5.  The rule appears on the **Business rules** page. Select **New rule** to create the second rule.

    ![](./media/image139.png)

6.  Enter +++Inventory at risk+++ as the **Name** and the following **Definition**. Link **Store** and **Inventory**, and then select **Create**.

    +++A store inventory position is at risk when projected on-hand inventory falls below safety stock before the next scheduled delivery.+++

    ![](./media/image140.png)

7.  Select **New rule** to create the third rule.

    ![](./media/image141.png)

8.  Enter +++Late replenishment+++ as the **Name** and the following **Definition**. Link **Shipment**, and then select **Create**.

    +++A replenishment shipment is late when its estimated arrival is more than four hours after its scheduled arrival.+++

    ![](./media/image142.png)

9.  Verify that the **Business rules** page lists three rules with their linked ontology elements.

    ![](./media/image143.png)

### Task 4: Save a version

A **version** is a named snapshot of the whole ontology definition. You can restore it later, for example if a change doesn’t work out.

1.  In the upper-right corner of the ontology, select **Version history**.

    ![](./media/image144.png)

2.  In the **Version history** pane, select **+ New version**.

    ![](./media/image145.png)

3.  Enter +++v1-live-session+++ in the **Version name** field, and then select **Save**.

    ![](./media/image146.png)

4.  Verify the notification **Version created** and that **v1-live-session** is listed in the **Version history** pane. Close the pane.

    ![](./media/image147.png)

## Exercise 5: Explore the ontology (12 min)

In this exercise, you explore the ontology in three ways, as in the Microsoft Learn tutorial *Ontology tutorial part 3: Explore the ontology*: canvas views, entity instances, and a materialized **graph**.

### Task 1: Explore the canvas views and entity instances

1.  Select **Home** in the breadcrumb. In the upper-right corner of the canvas, select **Full ontology** to see all entity types and relationships.

    ![](./media/image148.png)

2.  In the **Explorer** pane, select **Product**, and then select **Neighborhood**. The canvas shows only the entity types that are directly related to **Product**.

    ![](./media/image149.png)

3.  In the **Explorer** pane, select **Frozen Product**, and then select **Inheritance**. The canvas shows that **Frozen Product** is derived from **Product**, which has one derived type.

    ![](./media/image150.png)

    **Note:** If **Frozen Product** appears on its own, it wasn’t created with **Product** as its parent. Delete it and create it again, as described in Exercise 2, Task 3.

4.  In the **Explorer** pane, select **Product**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image151.png)

5.  Select the **Instances** tab. The list shows the product records from the **dimproducts** table. You didn’t copy any data: the ontology reads it from the bound table.

    ![](./media/image152.png)

    **Tip:** If instances don’t load, check that the source table exists with matching column names and that your account can read it.

### Task 2: Define entity type keys

The graph is **optional**: the ontology works without it. You add a graph when the *path* between things matters, for example “how does this store connect to these products?” Each entity type in the graph needs an **entity type key**, which is the column that uniquely identifies each record. You define keys for three entity types:

| Entity type | Entity type key |
|-------------|-----------------|
| Store       | LocationId      |
| Product     | ProductId       |
| Shipment    | ShipmentId      |

1.  Select **Home** in the breadcrumb. In the **Explorer** pane, select **Store**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image153.png)

2.  On the **Configure** page, select **Define entity type key**.

    ![](./media/image154.png)

3.  In the **Add or edit key** dialog, under **Property list**, select **LocationId**, and then select **Save**.

    ![](./media/image155.png)

4.  Select **Home** in the breadcrumb. In the **Explorer** pane, select **Product**, and then select **View Entity Type details**.

    ![](./media/image156.png)

5.  Select **Define entity type key**.

    ![](./media/image157.png)

6.  Select **ProductId**, and then select **Save**.

    ![](./media/image158.png)

7.  Repeat steps 4 to 6 for **Shipment**: select **Define entity type key**, select **ShipmentId**, and then select **Save**.

    ![](./media/image159.png)

**Note:** You only need keys for the entity types that go into the graph. **Refrigeration Telemetry** comes from the eventhouse, and only lakehouse (delta) tables can be projected into the graph.

### Task 3: Materialize the graph(Optional)
[!IMPORTANT] Materializing the entire ontology can take more than one hours to complete. This is a temporary issue. To avoid extended processing times, materialize only the required components.

1.  Select **Home** in the breadcrumb, and then select **Manage graph** on the ribbon.

    ![](./media/image160.png)

2.  The **Configure Graph** page opens on **Choose what to project**. **Materialization status** shows **Graph not materialized**. In the **Entities** list, review the **Status** column:

    - **Store**, **Product**, and **Shipment** are **Eligible**, because you defined their keys.

    - The other entity types are **Ineligible**. Select **Ineligible** next to an entity type to see the reason (no entity type key, or an eventhouse source).

3.  Make sure that only **Store**, **Product**, and **Shipment** are selected. Select **\>** next to **Shipment** and verify that the **deliversTo** and **contains** relationships are selected. In the **Preview** pane, the selected entity types are blue. Select **Continue**.

    ![](./media/image161.png)

4.  On the **Projection summary** page, review the three entity types and two relationships, and then select **Materialize**.

    ![](./media/image162.png)

5.  A **Creating graph model** notification appears. Wait until **Materialization status** shows **Graph materialized** and a **Complete** refresh status. This usually takes a few minutes.

    ![](./media/image163.png)

    ![](./media/image164.png)

    **Instructor tip:** If materialization takes longer than 3 to 4 minutes, continue with Exercise 6 and come back to Task 4 afterwards.

### Task 4: Explore the graph with a path query

1.  Return to **RetailSalesOntology**, and on the ribbon select **Explore graph**. (You can also open the graph model **RetailSalesOntology_graph\_…** from your workspace and select **Query** \> **Query now**.)

2.  The graph queryset opens. On the right side, select the puzzle piece icon to expand the **Components** pane.

    ![](./media/image165.png)

3.  In the **Components** pane, under **Nodes**, select **Store**, **Product**, and **Shipment**. Under **Edges**, select **Shipment_Store** and **Shipment_Product**. The nodes and edges are added to the canvas.

    ![](./media/image166.png)

4.  On the ribbon, select **Path query**, and confirm **Switch** if prompted. Enter the following details, and then select **Run**:

    - **Start node**: **Store**

    - **End node**: **Product**

    - **Filter start node**: **City** = +++Seattle+++

    - **Max hops**: **2**

    ![](./media/image167.png)

    **Note:** The screenshots for this step and the next show a Store-to-Supplier query from the full lab. In this session, select **Product** as the **End node** and leave **Filter end node** empty.

5.  Review the result in the query canvas and in the **Results** pane. Each path goes **Store ← Shipment → Product**: it shows which products are shipped to the Seattle store.

    ![](./media/image168.png)

6.  Return to **RetailSalesOntology**.

## Exercise 6: Ask questions with the Ontology agent (8 min)

The **Ontology agent (preview)** is an AI assistant inside the ontology. It reads your entity types, relationships, metadata, and rules, and queries the bound data: SQL for lakehouse tables and KQL for eventhouse tables.

### Task 1: Ask questions in natural language

1.  On the **Home** ribbon, select **Ontology agent**.

    ![](./media/image169.png)

2.  The **Ontology Agent** pane opens on the right. Verify that **Plan** mode is selected. In Plan mode, the agent can query and explain the ontology, but it doesn’t change anything.

    ![](./media/image170.png)

3.  In the **Say something** box, enter the following question, and then select the **Send** arrow:

    +++Which frozen products are stocked at Tier 1 stores in the West?+++

    ![](./media/image171.png)

4.  Review the answer. The agent interprets *frozen products* as products with **StorageClass = FROZEN** and lists three products (**Four Cheese Pizza**, **Vanilla Bean Ice Cream**, and **Wild Blueberries**), each stocked at **Seattle Market**, **Portland Market**, and **San Francisco Market**. Expand **Reasoning** to see how the agent used the ontology.

    ![](./media/image172.png)

5.  Enter the follow-up question, and then select **Send**:

    +++Which of those inventory positions are below safety stock?+++

    ![](./media/image173.png)

6.  Review the answer. **Vanilla Bean Ice Cream** is below safety stock at **Portland Market** (6 on hand, safety stock 18) and at **Seattle Market** (8 on hand, safety stock 20).

    ![](./media/image174.png)

7.  Enter the next question, and then select **Send**:

    +++Which affected stores had a qualifying refrigeration-temperature exception?+++

    ![](./media/image175.png)

8.  Review the answer. **San Francisco Market** and **Seattle Market** each had a cold-chain exception window, with one refrigeration unit involved.

    ![](./media/image176.png)

### Task 2: Answer the scenario question

1.  Enter the Caldova Pharmaceuticals scenario question, and then select **Send**:

    +++Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.+++

    ![](./media/image177.png)

2.  Review the answer. The agent combines inventory, telemetry, store, and shipment data through the ontology, and applies your definitions (Tier 1, on-shelf availability below 95%, and the cold-chain exception rule). **Seattle Market** meets all three conditions: one frozen product below safety stock, on-shelf availability of about **92.55%**, and a recent refrigeration-temperature exception. Its next inbound shipment is **SH-1001**.

    ![](./media/image178.png)

    **Note:** Answers can vary between runs, because the agent decides how to interpret terms such as *recent*. It states its assumptions in the answer.

**Discussion (instructor):** You never wrote a join. The relationships connected the tables, the metadata defined “Tier 1” and “low on-shelf availability”, and the rules defined the exceptions. Every agent that uses this ontology gets the same definitions.

## Exercise 7: Create and test a Fabric data agent over the ontology (12 min)

The Ontology agent is a tool for the people who *build* the ontology. The Caldova Pharmaceuticals operations team needs its own assistant that they can use without opening the ontology editor. In this exercise, you create a **Fabric data agent** named **Caldova Ops Agent** and add **RetailSalesOntology** as its source.

How it works: the **ontology** provides the business meaning (entity types, relationships, descriptions, metadata, and rules). The **data agent** uses that meaning to understand a question, picks the right underlying source, and generates a read-only query: **SQL** for the lakehouse or **KQL** for the eventhouse. The query always runs with the signed-in user’s own permissions.

### Task 1: Create the data agent and connect the ontology

1.  In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>**.

    ![](./media/image179.png)

2.  Select **+ New item**. In the **New item** pane, search for +++Data agent+++, and then select **Data agent**.

    ![](./media/image180.png)

3.  In the **Create data agent** dialog, enter +++Caldova Ops Agent+++, and then select **Create**.

    ![](./media/image181.png)

4.  On the **Build your data agent** page, select **Add an ontology**. (You can also select **Add sources** \> **Ontology** in the **Explorer** pane.)

    ![](./media/image182.png)

5.  In the **OneLake catalog** window, select **RetailSalesOntology**, and then select **Add**.

    ![](./media/image183.png)

6.  In the **Explorer** pane, expand **RetailSalesOntology** and **Ontology data sources**. Review the seven entity types and the two underlying data sources: **IQ_Lakehouse** and **TelemetryDataEH**.

    ![](./media/image184.png)

**Checkpoint:** The data agent shows **RetailSalesOntology** as a source, with the lakehouse and the eventhouse listed under **Ontology data sources**.

### Task 2: Add agent instructions and set the runtime

1.  On the **Home** ribbon, select **Agent instructions**.

    ![](./media/image185.png)

2.  In the **Agent instructions** pane, enter the following text:

    +++You are the Caldova Ops Agent for the Caldova Pharmaceuticals operations team. Answer questions about stores, products, inventory, shipments, refrigeration units, and refrigeration telemetry. Use the business definitions, metadata, and rules in RetailSalesOntology. When a question uses a vague term such as “recent”, state the assumption you used. Show store and product names, not only IDs. Present lists as tables, sorted by the most urgent issue first. If the data can’t answer the question, say so instead of guessing.+++

    ![](./media/image186.png)

3.  On the ribbon, next to **Runtime**, select **Preview**.

    **Important:** Microsoft recommends the **Preview** runtime when an ontology is the data source. With the **Standard** runtime, the agent can fail to find the join path between entity types and return no data.

**Tip:** Keep shared business definitions, such as *Tier 1* or *Low On-Shelf Availability*, in the **ontology**, not in the agent instructions. Then every agent that uses the ontology gets the same definitions.

### Task 3: Test the data agent

In each step, enter the prompt in the **Ask a question to test the data agent's response** box, and then select the **Send** arrow. After each answer, expand the steps under it to see which source the agent used and the query that it generated.

1.  Enter the following prompt:

    +++Which frozen products are stocked at Tier 1 stores in the West?+++

    ![](./media/image200.png)

2.  Review the answer. The agent returns a table of the three frozen products (**Four Cheese Pizza**, **Wild Blueberries**, and **Vanilla Bean Ice Cream**) and the Tier 1 West stores that stock them.

    ![](./media/image201.png)

3.  Scroll down to see the detailed results table that the agent returned.

    ![](./media/image202.png)

4.  Enter the follow-up prompt:

    +++Which of those inventory positions are below safety stock?+++

    ![](./media/image203.png)

    Review the answer. **Vanilla Bean Ice Cream** is below safety stock at **Portland Market** (6 on hand) and **Seattle Market** (8 on hand).

    ![](./media/image204.png)

5.  Try the following prompts. Each one tests a different part of the ontology:

    - **Business definition from the metadata:** +++What is the on-shelf availability of frozen products for each store? Flag the stores with low on-shelf availability.+++

      ![](./media/image205.png)

      Review the answer. The agent can also show the result as a chart.

      ![](./media/image206.png)

    - **Telemetry from the eventhouse (KQL):** +++Which refrigeration units in Seattle had the highest temperature readings?+++

      ![](./media/image207.png)

6.  Ask the scenario question in two parts. The data agent sends each question to one underlying source, so it doesn't combine the lakehouse and the eventhouse in a single query:

    - +++Which Tier 1 stores in the West have frozen products below safety stock and on-shelf availability below target? Show the next inbound shipment for each store.+++

      Review the answer. The agent lists **Portland Market** and **Seattle Market**.

      ![](./media/image208.png)

    - +++For those stores, did any refrigeration unit stay above -18 °C for more than 20 minutes recently?+++

      **Note:** The agent might reply that it can't verify this, because the answer needs a join between the lakehouse and the eventhouse, and *recently* isn't defined.

    Compare the results with the Ontology agent's answer in Exercise 6.

7.  To start a new conversation at any time, select **Clear chat** (the brush icon at the top of the test pane).

**More prompts to try (optional):**

- +++Which stores have a cold-chain exception according to the Cold-chain exception rule?+++

- +++List the late replenishment shipments and how late each one is.+++

- +++Which products are stocked at the most stores?+++

- +++Summarize the inventory health of Portland Market.+++

**Troubleshooting:** If an answer looks wrong or ignores a definition, select **...** next to **RetailSalesOntology** in the **Explorer** pane and select **Download ontology context** to check what the agent received. If you changed the ontology, select **Refresh**; otherwise, the agent picks up ontology changes within about 10 minutes.

### Task 4: Publish the data agent

1.  On the **Home** ribbon, select **Publish**.

    ![](./media/image209.png)

2.  In the **Publish data agent** dialog, enter the following description, and then select **Publish**:

    +++Answers Caldova Pharmaceuticals operations questions about store inventory, safety stock, on-shelf availability, inbound shipments, refrigeration units, and freezer telemetry, using the RetailSalesOntology business definitions and rules.+++

    ![](./media/image210.png)

3.  Verify that the agent is published. You can switch between the **Draft** and **Published** versions from the menu in the upper-right corner.

**Note:** Colleagues need **Read** access to the ontology, the lakehouse, and the eventhouse. Sharing the agent doesn't give access to the data, because queries always run with the user's own permissions. After publishing, the agent can also be used from **Microsoft 365 Copilot**, **Teams**, **Copilot Studio**, and **Microsoft Foundry**.

## Exercise 8: Clean up

1.  In the left navigation bar, select your workspace, and then select **Workspace settings** in the upper-right corner.

    ![](./media/image211.png)

2.  On the **General** tab, scroll down to **Delete workspace**, select **Remove this workspace**, and then confirm the deletion.

    ![](./media/image212.png)

**Note:** Deleting the workspace also deletes the ontology, the graph model, and the data agent. If you plan to try the optional extensions, do them before you clean up.

## Optional extensions (after the session)

These tasks come from the full V6 lab guide. Each takes 5–10 minutes.

### Extension A: Add a Sale entity type from a semantic model with the Ontology agent (10 min)

1.  In the workspace, select **Import \> Report, Paginated Report or Workbook \> From this computer**, and upload **C:\LabFiles\Lab1\SalesReport.pbix**.

2.  In the ontology, open the **Ontology agent** in **Plan** mode and enter +++Create a new entity type called Sale, bound to data in the Sales table from the SalesReport semantic model inside this workspace.+++

3.  Select the preview action in the agent’s response to see the proposed change in the canvas. Switch to **Act** mode, enter +++Apply the entity type plan+++, and verify that **Sale** has the metrics **Gross Margin %** and **Net Sales**.

### Extension B: Organize with a namespace (5 min)

1.  Select **Home \> Manage \> Namespaces \> New**, enter +++ColdChain+++, and select **Create**.

2.  Open **Refrigeration Unit** and **Refrigeration Telemetry**, and on the **Configure** page change the namespace in the **Details** section to **ColdChain**.

## Summary

In this lab, you built a business-friendly model of Caldova Pharmaceuticals' store operations. You loaded store, product, inventory, shipment, and refrigeration unit data into a lakehouse, and freezer telemetry into an eventhouse. You then bound seven entity types to that data, including the inherited **Frozen Product**, and connected them with six relationship types.

You added the business definitions and rules that Caldova's teams share, saved a version, explored the ontology, and materialized a graph to follow the path from a store to its products. The **Ontology agent** then answered a question that combines inventory, refrigeration telemetry, store, and shipment data in plain English, without you writing a single join.

Finally, you connected the same ontology to a **Fabric data agent** named **Caldova Ops Agent**, tested it with business prompts, and published it. Caldova's operations team can now:

- Find the stores that need action first.
- Check stock levels, freezer exceptions, and inbound shipments by asking questions in plain English.
- Get answers based on the same business definitions every time.

For the full experience, including the Supplier graph path, the Sale entity type from a semantic model, namespaces, shared properties, and GitHub Copilot integration, use the full lab guide *Use Case 1 – V6 (November 2026)*.
