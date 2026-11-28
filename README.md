# ShareLink

ShareLink is a RESTful backend application for sharing and managing links. It provides API endpoints for users to publish link posts, organize posts with tags, and interact with shared content through comments and likes.

The application is built with ASP.NET Core Web API and uses Entity Framework Core to persist data in Microsoft SQL Server.

## Features

- **User management:** Create, retrieve, update, and delete user records.
- **Link posts:** Create posts containing a link, title, image, description, author, and active status.
- **Post management:** Retrieve all posts or a post by ID, update posts, and delete posts.
- **Tags:** Add and retrieve tags, and associate multiple tags with posts.
- **Comments:** Add comments to posts, retrieve comments for a post, and delete comments.
- **Likes:** Add likes to posts and retrieve or delete like records.
- **Post summaries:** The posts listing includes each post's tags, like count, comment count, and shared date.
- **Swagger/OpenAPI:** Explore and test the API interactively in the development environment.

## Technology Stack

| Component | Technology |
|---|---|
| Backend framework | ASP.NET Core Web API |
| Target framework | .NET 6 |
| Language | C# |
| ORM | Entity Framework Core 6 |
| Database | Microsoft SQL Server |
| API documentation | Swagger / Swashbuckle |
| Data access | Entity Framework Core migrations |

## Project Structure

```text
ShareLink/
├── WebApplication1.sln
└── WebApplication1/
    ├── Controllers/
    │   ├── CommentsController.cs
    │   ├── LikesController.cs
    │   ├── PostTagsController.cs
    │   ├── PostsController.cs
    │   ├── TagsController.cs
    │   └── UsersController.cs
    ├── Data/
    │   ├── AppDbContext.cs
    │   ├── Models/
    │   │   ├── Comment.cs
    │   │   ├── Like.cs
    │   │   ├── Post.cs
    │   │   ├── PostTag.cs
    │   │   ├── Tag.cs
    │   │   ├── User.cs
    │   │   └── ViewModels/
    │   └── Services/
    │       ├── CommentsService.cs
    │       ├── LikesService.cs
    │       ├── PostTagsService.cs
    │       ├── PostsService.cs
    │       ├── TagsService.cs
    │       └── UsersService.cs
    ├── Migrations/
    ├── Program.cs
    ├── appsettings.json
    └── WebApplication1.csproj
```

### Architecture

The project separates HTTP handling, business/data operations, and persistence:

- **Controllers** define the REST API routes and handle incoming requests.
- **Services** implement operations for users, posts, tags, comments, and likes.
- **Models and view models** represent database entities and request/response data.
- **AppDbContext** defines the Entity Framework Core database context and entity relationships.
- **Migrations** contain the database schema changes managed by Entity Framework Core.

Posts and tags are connected through a `PostTag` join entity, allowing a post to have multiple tags and a tag to be associated with multiple posts. Comments and likes are associated with both a post and a user.

## Getting Started

### Prerequisites

Make sure the following are installed:

- .NET 6 SDK
- Microsoft SQL Server (local or remote instance)
- Visual Studio 2022 or another IDE/editor that supports .NET
- Entity Framework Core CLI tools (for database migrations)

### 1. Clone the repository

```bash
git clone https://github.com/saharmansourirad/ShareLink.git
cd ShareLink
```

### 2. Configure the database connection

Open `WebApplication1/appsettings.json` and configure the `DefaultConnectionString` entry for your SQL Server instance.

For example:

```json
{
  "ConnectionStrings": {
    "DefaultConnectionString": "Server=YOUR_SERVER;Database=ShareLinkDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Use the authentication method appropriate for your SQL Server setup. For SQL Server username/password authentication, use a securely managed local configuration or environment-specific secret rather than committing credentials to source control.

### 3. Apply database migrations

From the directory containing `WebApplication1.csproj`, run:

```bash
cd WebApplication1
dotnet tool install --global dotnet-ef --version 6.0.9
dotnet ef database update
```

If the EF Core CLI tool is already installed, you can skip the installation command. The project includes EF Core migrations for creating and updating the database schema.

### 4. Run the application

From the `WebApplication1` directory:

```bash
dotnet restore
dotnet run
```

The development launch profile is configured to use:

- HTTPS: `https://localhost:7219`
- HTTP: `http://localhost:5219`

### 5. Explore the API

When running in the Development environment, Swagger UI is enabled. Open:

```text
https://localhost:7219/swagger
```

If your launch profile selects a different port, use the URL printed by `dotnet run`.

## API Overview

All endpoints are prefixed with `/api`.

| Resource | Method | Route | Description |
|---|---|---|---|
| Posts | GET | `/api/Posts/get-all-posts` | Get all posts, including tag names and like/comment counts |
| Posts | GET | `/api/Posts/get-post-by-id/{id}` | Get a post by ID |
| Posts | POST | `/api/Posts/add-post` | Create a post |
| Posts | PUT | `/api/Posts/update-post-by-id/{id}` | Update a post |
| Posts | DELETE | `/api/Posts/delete-post-by-id/{id}` | Delete a post |
| Users | POST | `/api/Users/add-user` | Create a user |
| Users | GET | `/api/Users/get-all-user` | Get all users |
| Users | GET | `/api/Users/get-user-by-id/{id}` | Get a user by ID |
| Users | GET | `/api/Users/get-user-by-username?username={username}` | Get a user by username |
| Users | PUT | `/api/Users/update-user-by-id/{id}` | Update a user |
| Users | DELETE | `/api/Users/delete-user-by-id/{id}` | Delete a user |
| Tags | POST | `/api/Tags/add-tag` | Create a tag |
| Tags | GET | `/api/Tags/get-all-tags` | Get all tags |
| Tags | GET | `/api/Tags/get-tag-by-id/{id}` | Get a tag by ID |
| Tags | DELETE | `/api/Tags/delete-tag-by-id/{id}` | Deactivate a tag |
| Tags | DELETE | `/api/Tags/delet-tag-by-tagname?tagname={tagname}` | Delete a tag by name |
| Comments | POST | `/api/Comments/add-comment` | Add a comment |
| Comments | GET | `/api/Comments/get-all-comments-by-postid?postId={postId}` | Get comments for a post |
| Comments | GET | `/api/Comments/get-comment-by-id/{id}` | Get a comment by ID |
| Comments | DELETE | `/api/Comments/delete-comment-by-id/{id}` | Delete a comment |
| Comments | DELETE | `/api/Comments/delete-commenrts-by-postid/{postid}` | Delete comments for a post |
| Likes | POST | `/api/Likes/add-like` | Add a like |
| Likes | GET | `/api/Likes/get-all-likes` | Get all likes |
| Likes | GET | `/api/Likes/get-like-by-postid/{postid}` | Get a like by post ID |
| Likes | DELETE | `/api/Likes/delete-like-by-postid/{postid}` | Delete a like by post ID |

The route names above reflect the current controller attributes in the source code.

## Example Request

Create a post using `POST /api/Posts/add-post`:

```json
{
  "userName": "jane",
  "link": "https://example.com/article",
  "image": "https://example.com/image.jpg",
  "title": "An interesting article",
  "date": 0,
  "time": 0,
  "discription": "A short description of the shared link.",
  "isActive": true,
  "likeCount": 0,
  "commentCount": 0,
  "tags": [
    "technology",
    "development"
  ]
}
```

The post creation service records the current date and time and creates or reuses the supplied tags when associating them with the post.

## Configuration and Security Notes

- Keep database credentials out of committed configuration files. Use .NET user secrets, environment variables, or a secure deployment configuration.
- The checked-in `appsettings.json` in the supplied project archive contains a database connection string with credentials. If those credentials are real or have been used, rotate them and remove the secret from the repository history before making the repository public.
- The API currently enables permissive CORS (`AllowAnyOrigin`, `AllowAnyMethod`, and `AllowAnyHeader`). Restrict the allowed origins and methods before production deployment.
- The controllers currently call `UseAuthorization`, but the supplied project does not show an authentication setup or authorization policies. Do not treat the API as an authenticated system in its current form.
- Review password storage and account-management logic before production use. The user model currently represents `password` as an integer and stores a `salt` field; the supplied code does not demonstrate a secure password-hashing or authentication flow.

## Current Scope

This repository contains the backend Web API. The supplied source does not include a frontend application, automated test project, deployment configuration, or a documented authentication flow.

## License

No license file was included in the supplied project archive. Add a license if you intend to specify the terms under which others may use, modify, or distribute this project.
