# LAB_09_SMT - Product Management System (MVC)

**Student:** Zahid Bin Naseer (25-ST-072), Section B, 3rd Semester Software Engineering Technology
**Course:** Software Modeling Technologies (Lab) - Lab 9
**Teacher:** Sir Umar Hayat

## Objective
Design a web-based Product Management System in Visual Studio using the
ASP.NET Core MVC (Model-View-Controller) framework, where a user can add,
view, edit and delete product details in a table. Data is stored in
SQL Server.

## MVC parts
- **Model:** `Models/Product.cs` - Id, Title, Description, Image, Price,
  Quantity, Status, with validation attributes.
- **View:** `Views/Products/` - Index (table), Create, Edit, Delete pages.
- **Controller:** `Controllers/ProductsController.cs` - Index, Create,
  Edit, Delete and DeleteConfirmed actions.
- **Data:** `Data/ProductRepository.cs` - ADO.NET CRUD with
  `Microsoft.Data.SqlClient`.

## How to run
1. Make sure the SQL Server database and `dbo.products` table exist
   (same table as Lab 8).
2. Check `DefaultConnection` in `appsettings.json` and change the server
   name if your SQL Server instance is different.
3. Open `Zahid_Naseer_PMS_MVC_Lab_9.csproj` in Visual Studio and press F5,
   or run `dotnet run` in this folder.
4. Use **+ Add Product**, then Edit and Delete from the table.
