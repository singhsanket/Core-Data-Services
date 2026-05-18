🚀 SAP ABAP & CDS Development ProjectThis repository contains a comprehensive set of ABAP objects and Core Data Services (CDS) models built using Eclipse ABAP Development Tools (ADT). The project follows a bottom-up approach, starting from technical domains to advanced dynamic CDS View Entities.  📦 1. Infrastructure & DDIC ObjectsBefore building the logic, the following foundation objects were created within a dedicated ABAP Package:  Project: Connection to the SAP S/4HANA backend.  Domain (ZCUSTOM_ID_DOM): Defined as a CHAR type with a length of 10.  Data Element (ZCUSTOM_ID_DE): Assigned to the domain to provide business labels (e.g., "Customer ID").  🗄️ 2. Database TableA physical transparent table was created to store persistent business data.  zcustom_tableSQL@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #ALLOWED
define table zcustom_table {
  key client    : mandt;
  key custom_id : zcustom_id_de;
  cust_name     : abap.char(40);
  city          : abap.char(30);
}
  🔍 3. Core Data Services (CDS) ModelsThe project implements three levels of CDS views to demonstrate code-pushdown capabilities.  📜 DDIC-Based CDS ViewA traditional view that generates an underlying SQL view in the ABAP Dictionary.  SQL@AbapCatalog.sqlViewName: 'ZSQL_DDIC_V'
@AccessControl.authorizationCheck: #NOT_REQUIRED
define view Z_DDIC_VIEW as select from zcustom_table
{
  key custom_id,
  cust_name,
  city
}
  ⚡ CDS View Entity (Standard)A modern, high-performance entity that does not require an additional SQL view artifact.  SQL@AccessControl.authorizationCheck: #NOT_REQUIRED
define view entity Z_VIEW_ENTITY_WO as select from zcustom_table
{
  key custom_id,
  cust_name,
  city
}
  ⚙️ CDS View Entity (With Parameters)A dynamic view that allows runtime filtering based on user input.  SQL@AccessControl.authorizationCheck: #NOT_REQUIRED
define view entity Z_VIEW_ENTITY_PARAM 
  with parameters p_city : abap.char(30)
  as select from zcustom_table
{
  key custom_id,
  cust_name,
  city
} where city = $parameters.p_city
  🏆 4. Sanket Singh Project: Enhanced CDS AnalyticsThis specialized project integrates the previous objects into a business scenario for location-based customer tracking. It uses aggregation functions to provide real-time reporting.  Z_SANKET_PROJECTSQL@EndUserText.label: 'Sanket Singh Project View'
define view entity Z_SANKET_PROJECT
  with parameters p_target_city : abap.char(30)
  as select from Z_VIEW_ENTITY_WO 
{
    city,
    count( custom_id ) as TotalCustomers
} 
where city = $parameters.p_target_city
group by city
