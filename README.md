\# Contoso Sales Intelligence



\### Microsoft Fabric | Data Engineering | Power BI | DAX



\## 1. Project Overview



Contoso Sales Intelligence is a business intelligence project built with Microsoft Fabric. The goal is to transform raw sales data into meaningful business insights using a Lakehouse, a Semantic Model, DAX measures, and interactive Power BI reports.



\## 2. Technologies Used



\- Microsoft Fabric

\- OneLake / Lakehouse

\- Power BI

\- Semantic Models

\- DAX

\- Data Visualization

\- AI Data Agent concepts



\## 3. Data Architecture



The project uses three CSV datasets:



\- \*\*Customers\*\* – Customer information

\- \*\*Products\*\* – Product names, categories, prices and costs

\- \*\*Orders\*\* – Sales transactions, quantities, dates and statuses



\### Data Relationships



\- Customers (1) → Orders (\*)

\- Products (1) → Orders (\*)



\## 4. Business Metrics



| Measure | Result |

|---|---:|

| Total Revenue | €9,230 |

| Total Profit | €3,020 |

| Total Quantity | 20 |

| Total Orders | 8 |

| Total Customers | 5 |

| Orders Processing | 2 |

| Delivered Orders | 4 |

| Average Order Value | €1,153.75 |

| Average Profit | €377.50 |



\## 5. Power BI Dashboard



The interactive report includes:



\- Revenue and Profit KPI cards

\- Product revenue analysis

\- Product profit analysis

\- Customer overview

\- Order status analysis

\- Country and order status filters



\## 6. AI Data Agent Preparation



The Semantic Model was prepared for AI-assisted business analysis through:



\- Table descriptions

\- Column descriptions

\- Measure descriptions

\- Business definitions

\- Agent instructions



Actual Data Agent deployment remains pending because the current Fabric Trial capacity does not meet the required SKU conditions.



\## 7. Learning Outcomes



Through this project, I practiced:



\- Loading and organizing CSV data in a Lakehouse

\- Building relationships between tables

\- Creating DAX measures

\- Designing interactive Power BI reports

\- Understanding business metrics

\- Preparing semantic models for AI-based analysis



\## 8. Project Status



The Lakehouse, Semantic Model, DAX calculations and Power BI report have been implemented.



AI Data Agent preparation is complete, while actual deployment remains pending due to the Trial capacity limitation.





\## 9. Project Screenshots



\### Lakehouse – Data Storage



!\[Contoso Lakehouse](images/lakehouse.png)



\### Semantic Model – Data Relationships



!\[Semantic Model](images/semantic-model.png)



\### Power BI – Sales Dashboard



!\[Sales Dashboard](images/dashboard.png)



\## 10. Solution Architecture



The following diagram illustrates the architecture of the Contoso Sales Intelligence project, from source data to business reporting.



```mermaid

flowchart TD

&#x20;   A\["Source Data<br/>Customers.csv<br/>Products.csv<br/>Orders.csv"]



&#x20;   B\["Microsoft Fabric<br/>OneLake / Lakehouse<br/>ContosoLakehouse"]



&#x20;   C\["Lakehouse Tables<br/>Customers<br/>Products<br/>Orders"]



&#x20;   D\["Semantic Model<br/>ContosoSalesModel"]



&#x20;   E\["Relationships<br/>Customers 1 → \* Orders<br/>Products 1 → \* Orders"]



&#x20;   F\["DAX Measures<br/>Revenue<br/>Profit<br/>Quantity<br/>Orders"]



&#x20;   G\["Power BI Report<br/>Contoso-Sales-Report"]



&#x20;   H\["Business Insights<br/>KPIs<br/>Product Analysis<br/>Customer Analysis<br/>Order Status"]



&#x20;   I\["AI Data Agent Preparation<br/>Descriptions<br/>Business Rules<br/>Agent Instructions"]



&#x20;   A --> B

&#x20;   B --> C

&#x20;   C --> D

&#x20;   D --> E

&#x20;   D --> F

&#x20;   E --> G

&#x20;   F --> G

&#x20;   G --> H

&#x20;   D -.-> I



&#x20;   classDef source fill:#dbeafe,stroke:#2563eb,color:#1e3a8a

&#x20;   classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d

&#x20;   classDef model fill:#fef3c7,stroke:#d97706,color:#78350f

&#x20;   classDef report fill:#f3e8ff,stroke:#9333ea,color:#581c87

&#x20;   classDef ai fill:#fee2e2,stroke:#dc2626,color:#7f1d1d



&#x20;   class A source

&#x20;   class B,C storage

&#x20;   class D,E,F model

&#x20;   class G,H report

&#x20;   class I ai

```



\*\*Architecture explanation\*\*



1\. \*\*Source Data:\*\* Three CSV files provide customer, product and order information.

2\. \*\*Lakehouse:\*\* Microsoft Fabric stores the data in OneLake.

3\. \*\*Semantic Model:\*\* Relationships connect the three tables and DAX measures calculate business metrics.

4\. \*\*Power BI:\*\* The report presents interactive business insights.

5\. \*\*AI Preparation:\*\* The semantic model includes descriptions, business rules and instructions for future AI-assisted analysis.



\*\*Note:\*\* The AI Data Agent is prepared conceptually but has not been deployed because of the current Trial capacity limitation.



\## 11. Data Model and DAX Measures



\### Data Model Relationships



The Semantic Model contains three tables:



| Table | Primary Key | Purpose |

|---|---|---|

| Customers | customer\_id | Customer information |

| Products | product\_id | Product information and pricing |

| Orders | order\_id | Sales transactions |



Relationships:



\- `Customers\[customer\_id]` → `Orders\[customer\_id]` (One-to-Many)

\- `Products\[product\_id]` → `Orders\[product\_id]` (One-to-Many)



Both relationships use single-direction filtering.



\### Key DAX Measures



\*\*1. Total Revenue\*\*



Calculates total sales revenue using order quantity and product unit price.



```dax

Total Revenue =

SUMX(

&#x20;   Orders,

&#x20;   Orders\[quantity] \* RELATED(Products\[unit\_price])

)

```



\*\*2. Total Profit\*\*



Calculates total profit after product costs.



```dax

Total Profit =

SUMX(

&#x20;   Orders,

&#x20;   Orders\[quantity] \*

&#x20;   (

&#x20;       RELATED(Products\[unit\_price]) -

&#x20;       RELATED(Products\[unit\_cost])

&#x20;   )

)

```



\*\*3. Total Quantity\*\*



```dax

Total Quantity =

SUM(Orders\[quantity])

```



\*\*4. Total Orders\*\*



```dax

Total Orders =

COUNTROWS(Orders)

```



\*\*5. Total Customers\*\*



```dax

Total Customers =

DISTINCTCOUNT(Customers\[customer\_id])

```



\*\*6. Orders Processing\*\*



```dax

Orders Processing =

CALCULATE(

&#x20;   COUNTROWS(Orders),

&#x20;   Orders\[status] = "Processing"

)

```



\*\*7. Delivered Orders\*\*



```dax

Delivered Orders =

CALCULATE(

&#x20;   COUNTROWS(Orders),

&#x20;   Orders\[status] = "Delivered"

)

```



\*\*8. Average Order Value\*\*



```dax

Average Order Value =

DIVIDE(\[Total Revenue], \[Total Orders])

```



\*\*9. Average Profit\*\*



```dax

Average Profit =

DIVIDE(\[Total Profit], \[Total Orders])

```



\### Business Results



| KPI | Calculated Result |

|---|---:|

| Total Revenue | €9,230 |

| Total Profit | €3,020 |

| Total Quantity | 20 |

| Total Orders | 8 |

| Total Customers | 5 |

| Orders Processing | 2 |

| Delivered Orders | 4 |

| Average Order Value | €1,153.75 |

| Average Profit | €377.50 |



These measures provide the foundation for the Power BI sales dashboard and business analysis.



\## 12. Skills Demonstrated



\### Data Engineering

\- Data ingestion from CSV files

\- Lakehouse architecture

\- OneLake data storage

\- Structured data organization



\### Data Modeling

\- Relational data modeling

\- Primary and foreign keys

\- One-to-Many relationships

\- Semantic Model design



\### Business Intelligence

\- DAX calculations

\- KPI development

\- Revenue and profitability analysis

\- Interactive Power BI reports

\- Data visualization



\### Microsoft Fabric

\- Workspace management

\- Lakehouse creation

\- Semantic Model configuration

\- Power BI report development

\- AI-ready semantic model preparation



\## 13. Future Improvements



Potential next steps for this project include:



\- Implementing automated data ingestion pipelines

\- Adding data quality validation

\- Introducing incremental data refresh

\- Implementing a Star Schema

\- Adding time intelligence measures

\- Deploying a Fabric Data Agent when an eligible capacity is available



\## 14. Author



\*\*Sameer Rasa\*\*



GitHub: \[SameerRasa-sudo](https://github.com/SameerRasa-sudo)



Project: \[Contoso Sales Intelligence](https://github.com/SameerRasa-sudo/Contoso-Sales-Intelligence)

