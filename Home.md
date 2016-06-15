**Welcome to the EcommerceApplicationWithDataMining wiki!**
<p>Please do the following instructions before running the application;</p>
<p>1.Open MVCWebUI\Web.config file in Solution Explorer of Visual Studio and find the data source type in connectionstring tag.Edit data source name with your server name.(Change (localdb)\v11.0 with your server name.)</p>
`  <connectionStrings>`
    `<add name="EcommerceContext" providerName="System.Data.SqlCLient" connectionString="data source=(localdb)\v11.0;initial catalog=DB_Ecommerce;integrated security=True;" />`
  `</connectionStrings>`
<p>2.Delete Ecommerce.DAL/Migrations folder.</p>
<p>3.Open Package Manager Console.</p>
<p>‐Set Package source to nuget.org and Default Project to Ecommerce.DAL.
Write these commands to console step by step:
*  enable‐migrations
*  add‐migration initialCreate
*  update‐database<p>
<p>4.Run the application.<p>
<p>NOTE:In this project,MVCWebUI is a StartUp Project.<p>