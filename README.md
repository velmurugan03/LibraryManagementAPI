# 📚 Library Management System (Web API)

A simple **Library Management System** built using **.NET 9 Web API** and **Entity Framework Core (In-Memory Database)**.  
It provides basic CRUD (Create, Read, Update, Delete) operations for managing books in a library.

## 🚀 Features
- Add new books  
- View all books  
- Update book details  
- Delete books  
- RESTful API structure with Swagger UI

## 🛠️ Tech Stack
- .NET 9 Web API  
- Entity Framework Core (In-Memory)  
- Swagger UI for testing  

## 📂 Folder Structure
```
LibraryManagementAPI/
│
├── Controllers/
│   └── BooksController.cs
├── Data/
│   └── LibraryContext.cs
├── Models/
│   └── Book.cs
├── Program.cs
└── README.md
```

## 🔧 How to Run the Project

1. Open terminal in project folder  
2. Run:
   ```bash
   dotnet restore
   dotnet build
   dotnet run
   ```
3. Open browser →  
   👉 [http://localhost:5297/swagger](http://localhost:5297/swagger)

## 📘 API Endpoints

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/books` | Get all books |
| GET | `/api/books/{id}` | Get book by ID |
| POST | `/api/books` | Add new book |
| PUT | `/api/books/{id}` | Update existing book |
| DELETE | `/api/books/{id}` | Delete a book |

## 👨‍💻 Developer
**Developed by:** Velmurugan A  
For submission and learning purposes.
