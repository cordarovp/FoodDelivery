# Food Delivery ASP.NET Web Api

RESTful Web Api built in ASP.NET for managing orders, restaurants, food, reviews and users.

## Tech & Architecture
Techonologies:
* ASP.NET Core Web Api
* Entity Framework Core (Code-first approach, with Migrations and Seed data)
* SQL Server with LocalDb
* SwaggerUI

The application follows a 3-layer architecture to enforce separation of responsibility:
* Controller layer: Handles HTTP requests and returns standard HTTP responses.
* Service layer: Handles business logic and implements the Result Pattern for explicit success/failure handling.
* Repository layer: Handles communication with the database, implemented with Repository pattern for abstraction.


## Data Model & Relationships

The database consists of the following 5 entities:
* User - System users; Contain First and Last name, Geographical latitude and longitude, unique Username and Password and setting for admin rights (Also contains relationship collections for Orders and Reviews).
* Restaurant - Registered restaurants; Contain Geographical latitude and longitude (Also contain relationship collection for Orders and Time period when the last order was made).
* Food - Food items available for ordering; Contain Name of the Food, Food Price that must not be set to a negative value (Also contains relationship collection for Reviews).
* Order - Customer orders; Contains a date and time when it was Created and Delivered (Also contains relationship id's and references for User's, Restaurant's and Food's).
(Currently only in branch feature/review)
* Review - Food reviews; Contains a Rating value (From 1 to 5), a Comment section (That cannot excede more that 300 characters) and a Created data and time (Also contains relationship id's and references or User and Food).

Mermaid Diagram:

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ REVIEW : writes
    RESTAURANT |o--o{ ORDER : fulfills
    FOOD ||--o{ ORDER : "included in"
    FOOD ||--o{ REVIEW : receives

    USER {
        int Id PK
        string FirstName "Required, max 60"
        string LastName "Required, max 60"
        double GeoLat
        double GeoLon
        string Username "Required, 5-70 chars"
        string Password "Required"
        bool IsAdmin
        bool IsDeleted
        datetime DeletedAt "Nullable"
    }

    RESTAURANT {
        int Id PK
        double GeoLat "Required"
        double GeoLon "Required"
        datetime LatestOrderTime "Nullable"
        byte_array RowVersion "Concurrency Token"
        bool IsDeleted
        datetime DeletedAt "Nullable"
    }

    FOOD {
        int Id PK
        string Name "Required, max 100"
        decimal Price "Required, 14-2"
        bool IsDeleted
        datetime DeletedAt "Nullable"
    }

    ORDER {
        int Id PK
        datetime CreatedAt
        datetime DeliveredAt "Nullable"
        int UserId FK
        int RestaurantId FK "Nullable"
        int FoodId FK
        bool IsDeleted
        datetime DeletedAt "Nullable"
    }

    REVIEW {
        int Id PK
        int Rating "Required, 1-5"
        string Comment "Required, max 300"
        datetime CreatedAt
        int UserId FK
        int FoodId FK
        bool IsDeleted
        datetime DeletedAt "Nullable"
    }
```


---

## Setup & Running localy

### Prerequisites
* .NET SDK
* SQL Server LocalDb (Included with Visual Studio)

### Database & Seed Data
Migrations are already implemented.
You do not need to run 'dotnet ef database update' manually if you are in the development enviroment. In this enviroment the application automatically runs the following on startup for a clean state:
1. 'EnsureDeleted()' - Drops any existing local database.
2. 'Migrate()' - Applies all EF Core code-first migrations.
3. 'UseSeeding()' - Populates the database with initial Seed Data.

If you are not in development enviroment. Please run 'dotnet ef database drop --force' for cleaning the database of all existing data. Then run 'dotnet ef database update' for reseeding the database.


### Configuration
Delivery wait time (in minutes) is configured per enviroment:
* 'appsetting.Development.json': Is set to '0.25' (15 seconds) for fast local testing.
* 'appsetting.json': Is set to '15' (15 minutes).


### Running the Application
1. Navigate to the project directory.
2. Run the application via 'dotnet run' or Visual Studio 'F5' shortcut to run with Debugging ('CTRL + F5' without Debugging).
3. Open Swagger in browser (For local it is set to 'https://localhost:7015' in launchSettings.json). 


## Project checklist:

-Functionalites:
  - [ ] Add food
    - [x] Name
    - [x] Price
    - [ ] Picture

  - [x] List Food
  - [x] Food Details
  - [x] Delete Food
  - [x] Add Restaurant
  - [x] Delete Restaurant
  - [x] Order Food
  - [x] User sing up
  - [ ] User login

-Roles:
  - [ ] Admin
  - [ ] User

-Bonus:

  **(All are currently in branch feature/review)**
  - [x] Food Rating
  - [x] Sort food by rating
  - [x] User comments
  - [x] Show only one comment, with option for more

-Database:
  - [x] Relation database of choice (SQLServer with LocalDb)
  - [x] Code-first approach
  - [x] Every change thru migration
  - [x] Seed data

API Documentation:
  - [x] SwaggerUI Added

-Repository:
  - [x] GitHub repo
  - [x] Mentor added as collaborator
  - [x] Readme with instructions

-Commit Message:
  - [x] Correct messages for commits

-Other:
  - [ ] Create Account
  - [x] Calculate nearest restaurant
  - [x] Delegate to next nearest available restaurant
  - [x] Restaurant busy for 15 min after order
