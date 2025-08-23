# ABC_Retailers_Part1
ABC Retailers is a web-based e-commerce platform that enables customers to browse products, place orders, and manage purchases online. Built with ASP.NET Core MVC and integrated with Azure Blob Storage, it provides secure image storage, efficient product management, and a streamlined shopping experience.


ABC Retailers
ABC Retailers is an ASP.NET Core MVC web application designed to manage products, customers, and orders for an online retail store. The system integrates with Azure Blob Storage for handling product image uploads and other media, ensuring secure and scalable file storage.

Features
Product Management

Add, view, edit, and delete products.

Upload product images stored in Azure Blob Storage.

Separate views for admin (with edit/delete) and customers (view-only).

Customer Management

Register and log in using a custom session-based system (no authentication middleware).

View customer-specific product listings.

Restrict certain pages to admin users only.

Order Management

Simple ordering process: select product → specify quantity → confirm order.

"Order Sent" confirmation page after placing orders.

Azure Integration

Product images are stored and retrieved from Azure Blob Storage.

Scalable and reliable cloud file handling.

Technology Stack
Backend: ASP.NET Core MVC

Frontend: Razor Views (HTML, CSS, Bootstrap)

Cloud Storage: Azure Blob Storage

Language: C#

IDE: Visual Studio

Getting Started
Prerequisites
.NET SDK 7.0+

Azure Storage Account with Blob Storage enabled

Visual Studio 2022 (or later)

Installation
Clone the Repository

bash
Copy
Edit
git clone https://github.com/nikhilereddy/ABC_Retailers_Part1.git
cd ABC-Retailers
Restore Packages

bash
Copy
Edit
dotnet restore
Configure Azure Blob Storage

In appsettings.json, set your Azure Storage connection string:

json
Copy
Edit
"AzureStorage": {
  "ConnectionString": "Your_Azure_Storage_Connection_String",
  "ContainerName": "productimages"
}
Build & Run

bash
Copy
Edit
dotnet run
Usage
Login / Registration: Create an account or log in to access ordering features.

Admin Access: Log in with the admin email (Admin@gmail.com) to manage products and view orders.

Product Uploads: Add products with images that are automatically uploaded to Azure Blob Storage.

Orders: Browse products, place orders, and receive confirmation.

Future Enhancements
Integration with Azure Table Storage for product and order metadata.

Email notifications for order confirmations.

Payment gateway integration.

Enhanced product search and filtering.

License
This project is licensed under the MIT License.
