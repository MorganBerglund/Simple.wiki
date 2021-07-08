.net in terminal or cmd

dotnet ef dbcontext scaffold "Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=Chinook" Microsoft.EntityFrameworkCore.SqlServer

dotnet ef dbcontext scaffold "Server=.\;Database=AdventureWorksLT2012;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -d 


## Package manager
PM> Scaffold-DbContext 'Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=Chinook' Microsoft.EntityFrameworkCore.SqlServer

PM> Scaffold-DbContext "Server=.\;Database=AdventureWorksLT2012;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Model -Context "AdventureContext" -DataAnnotations

 PM> Scaffold-DbContext "Server=localhost\SQLEXPRESS;Database=master;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -Tables "Employee" -OutputDir Models -ContextDir Context -Context EmployeeContext 

## Scaffolding with Overwriting

If you already have scaffolding and want to override existing files with new scaffolding (generated using new or updated schema) please use the below command.

 PM>Scaffold-DbContext ....... -Force 

Or

  dotnet ef dbcontext scaffold ... --force

Scaffold-DbContext 

“Server=localhost\SQLEXPRESS;Database=master;Trusted_Connection=True;” Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -Tables “EmployeeDB” -ContextDir Context -Context EmployeeContext

some of this can be found at https://www.thecodebuzz.com/efcore-scaffold-dbcontext-commands-orm-net-core/
