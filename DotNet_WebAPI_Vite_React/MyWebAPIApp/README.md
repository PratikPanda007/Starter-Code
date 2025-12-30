1. Create Dot Net WebAPI Project
dotnet new webapi -n MyWebAPIAPP

2. Go inside the project
cd MyWebAPIAPP

3. Add a Folder called 'ClientApp' and install React + Vite
npm create vite@latest ClientApp -- --template react-ts

4. Add SPA Support
dotnet add package Microsoft.AspNetCore.SpaServices.Extensions

5. Create a Solution fpr ypur Project
dotnet new sln -n MyWebAPIAPP

6. Open .sln file and right click on the Solution Explorer (Generally located on Right of the screen) and Add your .csproj file
Open the .sln and add your Project (.csproj)

7. Replace your Program.cs content with below code
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddMemoryCache();

builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowReact", policy =>
        policy.AllowAnyOrigin()
              .AllowAnyHeader()
              .AllowAnyMethod());
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}


app.UseDefaultFiles();   // looks for index.html
app.UseStaticFiles();    // serves wwwroot


app.UseHttpsRedirection();
app.UseCors("AllowReact");
app.MapControllers();

app.MapFallbackToFile("index.html");

app.Run();


8. Add Controllers folder and add any Controller ex HomeController
using Microsoft.AspNetCore.Mvc;
using MyWebAPIApp.Models;

namespace MyWebAPIApp.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class HomeController : Controller
    {
        // GET: api/home
        [HttpGet]
        public IActionResult Get()
        {
            return Ok(new
            {
                message = "Hello from HomeController (GET)",
                serverTime = DateTime.UtcNow
            });
        }

        // POST: api/home
        [HttpPost]
        public IActionResult Post([FromBody] HomeRequest request)
        {
            if (!ModelState.IsValid)
                return BadRequest(ModelState);

            return Ok(new
            {
                message = "Data received successfully (POST)",
                receivedData = request
            });
        }
    }
}


9. Add Models folder and add HomeRequest.cs
namespace MyWebAPIApp.Models
{
    public class HomeRequest
    {
        public string? Name { get; set; }
        public int Age { get; set; }
    }
}