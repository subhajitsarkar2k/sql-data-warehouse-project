# Project Requirements

## 1. Building the Data Warehouse (Data Engineering)

### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data from multiple source systems, enabling efficient data management and providing a foundation for analytical reporting and informed decision-making.

### Specifications

- **Data Sources:** Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality:** Cleanse and resolve data quality issues through data cleaning, standardization, and transformation before making the data available for analysis.
- **Integration:** Combine data from both source systems into a single, user-friendly data model designed to support analytical queries.
- **Data Modeling:** Develop a business-oriented data model using a Star Schema, including fact and dimension views in the Gold Layer.
- **Scope:** Focus on the latest dataset only; historization of data is not required.
- **Documentation:** Provide clear documentation of the data architecture, data flow, and data catalog to support business stakeholders and analytics teams.

## 2. Future Scope – BI & Analytics

### Objective
The Gold Layer is designed to provide analysis-ready datasets that can be used for future analytical and reporting purposes.

Although BI development and SQL-based analytical reporting are not included in the current project implementation, the data warehouse establishes a foundation for future analysis in the following areas:

- **Customer Behavior:** Analyze customer demographics, purchasing patterns, and customer segmentation.
- **Product Performance:** Evaluate product sales, revenue contribution, and category performance.
- **Sales Trends:** Identify sales patterns, revenue trends, and business performance over time.

These analytical use cases can be implemented in the future using SQL-based analytical queries and BI tools to generate meaningful business insights and support strategic decision-making.
