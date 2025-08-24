✅ Step 1: Create a .NET Project

If you don’t already have one, create a new project:

dotnet new webapi -n CodeFirstDemo
cd CodeFirstDemo

✅ Step 2: Install EF Core Packages

Run these commands (for SQL Server example):

dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools

✅ Step 3: Create Your Model

Inside Models/Employee.cs:

namespace CodeFirstDemo.Models
{
    public class Employee
    {
        public int Id { get; set; }  // Primary Key by convention
        public string Name { get; set; } = string.Empty;
        public string Designation { get; set; } = string.Empty;
        public decimal Salary { get; set; }
    }
}

✅ Step 4: Create the DbContext

Inside Data/AppDbContext.cs:

using Microsoft.EntityFrameworkCore;
using CodeFirstDemo.Models;

namespace CodeFirstDemo.Data
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

        public DbSet<Employee> Employees { get; set; }
    }
}

✅ Step 5: Configure Connection String

Open appsettings.json and add:

"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=CodeFirstDemoDb;Trusted_Connection=True;TrustServerCertificate=True;"
}

✅ Step 6: Register DbContext in Program.cs
using CodeFirstDemo.Data;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

// Add DbContext
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddControllers();
var app = builder.Build();

app.MapControllers();
app.Run();

✅ Step 7: Create Initial Migration

Run:

dotnet ef migrations add InitialCreate
dotnet ef database update


👉 This will create the database CodeFirstDemoDb with Employees table.

✅ Step 8: (Optional) Create a Controller to Test

Inside Controllers/EmployeeController.cs:

using Microsoft.AspNetCore.Mvc;
using CodeFirstDemo.Data;
using CodeFirstDemo.Models;

namespace CodeFirstDemo.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class EmployeeController : ControllerBase
    {
        private readonly AppDbContext _context;
        public EmployeeController(AppDbContext context)
        {
            _context = context;
        }

        [HttpGet]
        public IActionResult GetEmployees()
        {
            return Ok(_context.Employees.ToList());
        }

        [HttpPost]
        public IActionResult AddEmployee(Employee employee)
        {
            _context.Employees.Add(employee);
            _context.SaveChanges();
            return Ok(employee);
        }
    }
}

🎯 Summary
