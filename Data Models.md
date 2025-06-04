## Data Models

The DatingApp project relies on a well-defined set of data models to represent the core entities and relationships within the dating platform. These models serve as the foundation for storing user profiles, photos, messages, and connection information. The application leverages Entity Framework Core (EF Core) as the Object-Relational Mapper (ORM) to interact with the underlying database, allowing developers to work with data using .NET objects rather than writing raw SQL queries.

The design prioritizes clear representation of relationships between entities, enabling efficient querying and manipulation of related data. The models are defined as C# classes, typically located within the `BlazorApp/Models` directory, and are configured within the EF Core `DbContext` to map to database tables.

### Core Entity Models

The primary data models in the application include:

*   `AppUser`: Represents a user profile.
*   `Photo`: Represents a photo uploaded by a user.
*   `Like`: Represents a like action between two users.
*   `Message`: Represents a private message exchanged between users.
*   `City`: Represents a city, used for user location.

Each of these models is detailed below, including their key properties, purpose, and relationships.

#### AppUser (`BlazorApp/Models/AppUser.cs`)

The `AppUser` model is the central entity representing a user profile on the dating platform. It extends the `IdentityUser` class from `Microsoft.AspNetCore.Identity.EntityFrameworkCore`, which provides built-in properties essential for user authentication and management (like `Id`, `UserName`, `PasswordHash`, `Email`, etc.). This inheritance simplifies integrating with ASP.NET Core Identity for features like user registration, login, and role management, although the provided commit primarily focuses on profile aspects.

Key properties specific to the dating profile include:

*   `DateOfBirth`: `DateTime` - The user's birth date, used to calculate age.
*   `KnownAs`: `string` - The name the user wants to be known by, often a nickname or first name.
*   `CreatedAt`: `DateTime` - The date and time the user profile was created. Defaults to `DateTime.UtcNow`.
*   `LastActive`: `DateTime` - The date and time the user was last active. Defaults to `DateTime.UtcNow`.
*   `Gender`: `string` - The user's declared gender.
*   `Introduction`: `string` - A free-text field for the user to introduce themselves.
*   `LookingFor`: `string` - A free-text field describing what the user is looking for in a partner.
*   `Interests`: `string` - A free-text field listing the user's interests.
*   `City`: `string` - The city associated with the user's profile (Note: this is a simple string property, not a navigation property to the `City` model, which is used elsewhere, potentially for lookup lists).
*   `Country`: `string` - The country associated with the user's profile.

Relationships defined via navigation properties:

*   `Photos`: `ICollection<Photo>` - A collection of photos uploaded by the user. This represents a one-to-many relationship where one `AppUser` can have multiple `Photo`s. EF Core maps this by including a foreign key in the `Photo` table referencing the `AppUser` ID.
*   `LikedByUsers`: `ICollection<Like>` - A collection of `Like` entities where this `AppUser` is the *target* of the like. This is part of the many-to-many relationship modeling for likes, allowing lookup of who liked this user.
*   `LikedUsers`: `ICollection<Like>` - A collection of `Like` entities where this `AppUser` is the *source* of the like. This allows lookup of which users this user has liked.
*   `MessagesSent`: `ICollection<Message>` - A collection of `Message` entities where this `AppUser` is the sender.
*   `MessagesReceived`: `ICollection<Message>` - A collection of `Message` entities where this `AppUser` is the recipient.

Derived Property:

*   `Age`: `int` - Although not explicitly stored as a database column, the `AppUser` class likely includes a computed property (getter) for `Age` calculated based on `DateOfBirth`. This is a common pattern to avoid storing redundant or time-sensitive calculated data directly in the database.

The decision to inherit from `IdentityUser` streamlines user authentication and management by leveraging the robust ASP.NET Core Identity framework. Adding specific profile fields directly to this class keeps the core user entity cohesive. The use of `ICollection` for relationships allows EF Core to manage related entities effectively, supporting features like eager loading (loading related data along with the primary entity) or lazy loading (loading related data only when accessed).

#### Photo (`BlazorApp/Models/Photo.cs`)

The `Photo` model represents a single image associated with an `AppUser`. It stores information necessary to display and manage user photos, particularly when integrated with a cloud storage service like Cloudinary, which is commonly used for storing and serving images in web applications.

Key properties:

*   `Id`: `int` - Unique identifier for the photo. This is the primary key.
*   `Url`: `string` - The URL where the photo is stored and can be accessed (e.g., on a cloud storage service).
*   `IsMain`: `bool` - A flag indicating if this photo is the user's main profile picture. A user typically has only one main photo.
*   `PublicId`: `string` - The identifier used by the cloud storage service (like Cloudinary) to refer to this specific image. This is crucial for managing (updating/deleting) the photo on the cloud service.
*   `AppUserId`: `int` - Foreign key referencing the `Id` of the `AppUser` who owns this photo. This explicitly defines the one-to-many relationship.

Relationships:

*   `AppUser`: `AppUser` - Navigation property referencing the user who owns this photo. EF Core uses the `AppUserId` foreign key to establish this relationship.

The design separates photos into their own entity (`Photo`) rather than embedding photo URLs directly into `AppUser`. This is a good practice for handling multiple photos per user and allows for additional photo-specific data (like `IsMain`, `PublicId`) without cluttering the main user entity. The `PublicId` is a critical piece of information for interacting with external storage services.

#### Like (`BlazorApp/Models/Like.cs`)

The `Like` model represents a unidirectional "like" action from one user to another. This model is key to implementing the mutual liking feature ("matches") found in dating apps. It is implemented as an explicit entity to manage a many-to-many relationship between `AppUser`s. A user can like many other users, and a user can be liked by many other users. While EF Core can sometimes handle many-to-many relationships implicitly, creating a join entity like `Like` is preferred when you need to add data to the relationship itself (e.g., the date the like occurred) or when dealing with self-referencing relationships (like users liking users).

Key properties:

*   `SourceUserId`: `int` - Foreign key referencing the `Id` of the `AppUser` who initiated the like.
*   `SourceUser`: `AppUser` - Navigation property to the user who sent the like.
*   `TargetUserId`: `int` - Foreign key referencing the `Id` of the `AppUser` who is the target of the like.
*   `TargetUser`: `AppUser` - Navigation property to the user who received the like.

The combination of `SourceUserId` and `TargetUserId` forms a composite primary key for the `Like` entity, ensuring that a user cannot like the same target user more than once via this specific entity structure. This composite key must be configured in the EF Core `DbContext`.

This model effectively represents the "who liked whom" relationship. By querying `Like` entities, the application can determine mutual likes (matches) or retrieve lists of users a specific user has liked or been liked by. The use of a join table entity provides flexibility for future expansion, such as adding a timestamp to the like action.

#### Message (`BlazorApp/Models/Message.cs`)

The `Message` model represents a private message exchanged between two users. It captures the content of the message, the sender, the recipient, and important timestamps for tracking message status (sent, read).

Key properties:

*   `Id`: `int` - Unique identifier for the message.
*   `SenderId`: `int` - Foreign key referencing the `Id` of the `AppUser` who sent the message.
*   `SenderUsername`: `string` - The username of the sender (potentially cached here for easier access without joining the `AppUser` table, though linking via `SenderId` is primary).
*   `Sender`: `AppUser` - Navigation property to the user who sent the message.
*   `RecipientId`: `int` - Foreign key referencing the `Id` of the `AppUser` who received the message.
*   `RecipientUsername`: `string` - The username of the recipient (similarly, potentially cached).
*   `Recipient`: `AppUser` - Navigation property to the user who received the message.
*   `Content`: `string` - The actual text content of the message.
*   `DateRead`: `DateTime?` - A nullable `DateTime` indicating when the recipient read the message. A null value means the message is unread.
*   `MessageSent`: `DateTime` - The timestamp when the message was sent. Defaults to `DateTime.UtcNow`.
*   `SenderDeleted`: `bool` - Flag indicating if the sender has deleted the message from their view.
*   `RecipientDeleted`: `bool` - Flag indicating if the recipient has deleted the message from their view.

Relationships:

*   `Sender`: `AppUser` - The user who sent the message (one-to-many from `AppUser` to `Message`).
*   `Recipient`: `AppUser` - The user who received the message (one-to-many from `AppUser` to `Message`).

This model design is comprehensive, allowing for full conversation history tracking between two users. The inclusion of `DateRead` is crucial for providing read receipts or indicating new messages. The `SenderDeleted` and `RecipientDeleted` flags implement a "soft delete" mechanism for messages within a user's view – the message isn't removed from the database until *both* sender and recipient have deleted it, preserving the conversation for the other party. The nullable `DateRead` property is a common and effective way to represent an optional timestamp like "read status".

#### City (`BlazorApp/Models/City.cs`)

The `City` model appears to be a simple lookup entity, likely intended to provide a controlled list of cities for users to select from for their profile location.

Key properties:

*   `Id`: `int` - Unique identifier for the city.
*   `Name`: `string` - The name of the city.
*   `Country`: `string` - The country the city is located in.

Relationships:

*   Based on the `AppUser` model having `City` and `Country` as simple `string` properties rather than navigation properties to `City`, it seems the `City` model is *not* directly linked via a foreign key to `AppUser` in this commit. It might be used purely for populating dropdown lists or validation checks by services like `CityService.cs`. If it were directly linked, `AppUser` would have a `CityId` foreign key and a `City` navigation property.

The simplicity of the `City` model suggests its primary purpose is data normalization for location information or populating UI elements. Its lack of a direct relationship with `AppUser` (in the `AppUser` model definition) means lookups based on the `City` entity wouldn't directly involve joining to `AppUser` profiles via EF Core navigation properties; such lookups would likely be performed separately or by querying the `AppUser` table's string fields directly.

### Relationships and Navigation Properties

EF Core utilizes navigation properties defined within the models (`ICollection<Photo> Photos`, `AppUser Sender`, etc.) and foreign keys (like `AppUserId` in `Photo`, `SourceUserId`/`TargetUserId` in `Like`) to understand and manage relationships between entities.

*   **One-to-Many:** Represented by an `ICollection<T>` navigation property on the "one" side (e.g., `Photos` in `AppUser`) and a single navigation property of type `T` along with a foreign key property on the "many" side (e.g., `AppUser` and `AppUserId` in `Photo`). EF Core convention can often infer this based on property names (`AppUserId` mapping to `AppUser`).
*   **Many-to-Many:** Often represented by a join entity, as seen with the `Like` model. Both participating entities (`AppUser`) have `ICollection<TJoinEntity>` navigation properties (`LikedByUsers`, `LikedUsers`). The join entity (`Like`) has navigation properties and foreign keys back to both participating entities (`SourceUser`, `SourceUserId`, `TargetUser`, `TargetUserId`). EF Core configuration is typically needed in the `DbContext` (`OnModelCreating`) to define the composite primary key of the join table and clarify the two relationships back to the same entity type (`AppUser`).
*   **Self-Referencing Relationships:** The `Message` model exhibits a self-referencing aspect in that both `Sender` and `Recipient` are `AppUser`s. This is handled by having two distinct navigation properties (`Sender`, `Recipient`) and their corresponding foreign keys (`SenderId`, `RecipientId`) within the `Message` entity, both pointing back to the `AppUser` entity.

Using navigation properties simplifies querying. For example, to get all photos for a user, you can simply access `user.Photos` after loading the user entity, and EF Core will handle the necessary JOIN operations (either immediately if eager/lazy loading is configured, or when the collection is first accessed if lazy loading is enabled and the context is still alive).

### Database Context (`BlazorApp/Data/DataContext.cs` - assumed file location based on convention)

The data models are exposed to EF Core through a class that inherits from `DbContext`. This class contains `DbSet<TEntity>` properties for each root entity that needs to be queried or persisted (e.g., `DbSet<AppUser>`, `DbSet<Photo>`, `DbSet<Like>`, `DbSet<Message>`).

The `DbContext` is where EF Core's model building takes place. It can use conventions to infer table names, column names, primary keys, and basic relationships based on property names. However, for complex scenarios like composite keys or specific relationship configurations (like the `Like` many-to-many), the `OnModelCreating` method within the `DbContext` is typically overridden to use the Fluent API for explicit configuration.

For the `Like` entity representing the many-to-many `AppUser` relationship, the `OnModelCreating` method would contain configuration similar to this (conceptual, based on model structure):

```csharp
// Inside DataContext.OnModelCreating
modelBuilder.Entity<Like>()
    .HasKey(k => new { k.SourceUserId, k.TargetUserId }); // Define composite primary key

modelBuilder.Entity<Like>()
    .HasOne(s => s.SourceUser)
    .WithMany(l => l.LikedUsers) // Navigation property on AppUser for users they liked
    .HasForeignKey(s => s.SourceUserId)
    .OnDelete(DeleteBehavior.Cascade); // Or other appropriate behavior

modelBuilder.Entity<Like>()
    .HasOne(t => t.TargetUser)
    .WithMany(l => l.LikedByUsers) // Navigation property on AppUser for users who liked them
    .HasForeignKey(t => t.TargetUserId)
    .OnDelete(DeleteBehavior.NoAction); // Prevent cyclic cascade delete paths, common practice
```

Similarly, configuration for the `Message` entity might be needed to explicitly define the two separate relationships to `AppUser`:

```csharp
// Inside DataContext.OnModelCreating
modelBuilder.Entity<Message>()
    .HasOne(u => u.Recipient)
    .WithMany(m => m.MessagesReceived)
    .HasForeignKey(m => m.RecipientId)
    .OnDelete(DeleteBehavior.Restrict); // Prevent deleting user if they have messages

modelBuilder.Entity<Message>()
    .HasOne(u => u.Sender)
    .WithMany(m => m.MessagesSent)
    .HasForeignKey(m => m.SenderId)
    .OnDelete(DeleteBehavior.Restrict); // Or whatever desired behavior
```

These configurations are vital for EF Core to correctly understand the database schema and relationships when generating migrations or querying data.

### Model Validation (`BlazorApp/Models/Validations/*`)

Data integrity is enforced at the model level using data annotations and custom validation attributes. While standard attributes like `[Required]`, `[StringLength]`, `[DataType]` are often used, the project includes custom validation attributes (`BlazorApp/Models/Validations/PasswordValidationAttribute.cs`, `EmailValidationAttribute.cs`, `UserNameValidationAttribute.cs`) to apply specific business rules that go beyond basic data type checks.

*   `PasswordValidationAttribute`: Likely enforces minimum length, complexity requirements (uppercase, lowercase, numbers, special characters) for user passwords during registration or password changes. This enhances security by requiring stronger passwords.
*   `EmailValidationAttribute`: Validates that a given string conforms to a valid email address format. While ASP.NET Core Identity might handle basic email format validation, a custom attribute could add more specific checks or integration points if needed.
*   `UserNameValidationAttribute`: Ensures the username adheres to specific project requirements, such as allowed characters, minimum/maximum length, or preventing certain reserved names.

These validation attributes are applied directly to the properties within the model classes (e.g., `[UserNameValidation]` on the `UserName` property of a registration model). When these models are used in data binding (e.g., in API endpoints or Razor Components forms), the validation logic is automatically triggered by the ASP.NET Core or Blazor framework, and validation errors can be handled gracefully. This provides a first line of defense for data integrity before data even reaches the database layer.

### Data Initialization (`BlazorApp/Services/DataInitializationService.cs`)

The presence of a `DataInitializationService.cs` suggests a mechanism to seed the database with initial data. This is common practice for development environments, testing, or populating lookup tables (like `City`) or creating default users and profiles for demonstration purposes. This service would interact with the `DbContext` and the defined models to create and save instances of `AppUser`, `City`, etc., into the database upon application startup or migration application. This ensures a consistent starting state for development or testing.

### Design Considerations and Implementation Details

*   **EF Core as ORM:** The choice of EF Core provides a powerful and widely-used ORM for .NET applications. It simplifies database interactions, supports various database providers (SQL Server, PostgreSQL, SQLite, etc.), and offers features like LINQ-to-Entities for type-safe querying, migrations for schema evolution, and change tracking.
*   **IdentityUser Inheritance:** Integrating with ASP.NET Core Identity via inheritance is a standard and efficient way to handle authentication and authorization concerns, separating these from the application's core business logic models (`Photo`, `Message`, etc.).
*   **Explicit Join Table (`Like`):** While potentially more verbose than implicit many-to-many configuration, using an explicit join entity like `Like` is generally more flexible. It allows adding properties to the relationship itself (e.g., `DateLiked`) if requirements change in the future. It also makes querying the join relationship directly easier.
*   **Soft Delete (`Message`):** Implementing soft delete for messages using flags (`SenderDeleted`, `RecipientDeleted`) is a common pattern. It allows users to "delete" messages from their view without immediately removing them from the database, preserving the conversation for the other participant until they also delete it. This requires careful handling in queries to filter out messages marked as deleted by the current user.
*   **Navigation Properties:** The extensive use of navigation properties simplifies traversing the data graph. For example, fetching a user and their photos is straightforward (`_context.Users.Include(u => u.Photos).FirstOrDefaultAsync(...)`).

### Data Model Relationships Visualized

The relationships between the core data models can be visualized using a class diagram.

This diagram illustrates the primary entities and how they are linked through foreign keys and navigation properties.

```mermaid
classDiagram
    class AppUser {
        +int Id
        +string UserName
        +string KnownAs
        +DateTime DateOfBirth
        +string Gender
        +string Introduction
        +string LookingFor
        +string Interests
        +string City
        +string Country
        +DateTime CreatedAt
        +DateTime LastActive
        +ICollection~Photo~ Photos
        +ICollection~Like~ LikedByUsers
        +ICollection~Like~ LikedUsers
        +ICollection~Message~ MessagesSent
        +ICollection~Message~ MessagesReceived
    }

    class Photo {
        +int Id
        +string Url
        +bool IsMain
        +string PublicId
        +int AppUserId
        +AppUser AppUser
    }

    class Like {
        +int SourceUserId
        +int TargetUserId
        +AppUser SourceUser
        +AppUser TargetUser
    }

    class Message {
        +int Id
        +int SenderId
        +string SenderUsername
        +AppUser Sender
        +int RecipientId
        +string RecipientUsername
        +AppUser Recipient
        +string Content
        +DateTime? DateRead
        +DateTime MessageSent
        +bool SenderDeleted
        +bool RecipientDeleted
    }

    class City {
        +int Id
        +string Name
        +string Country
    }

    AppUser "1" -- "0..*" Photo : has
    AppUser "1" -- "0..*" Message : sent
    AppUser "1" -- "0..*" Message : received
    AppUser "*" -- "0..*" Like : liked by
    AppUser "*" -- "0..*" Like : likes
    Like "1" -- "1" AppUser : SourceUser
    Like "1" -- "1" AppUser : TargetUser

    %% Note: AppUser has City/Country as strings,
    %%       not a direct relationship to the City entity in this commit.
    
```

### Methodology for Identifying Key Data Model Aspects

To generate this detailed "Data Models" section, the following methodology was employed:

1.  **Locate Model Definitions:** The primary source of information was the `BlazorApp/Models` directory. This is the standard location for defining entity classes in ASP.NET Core projects. Files like `AppUser.cs`, `Photo.cs`, `Like.cs`, `Message.cs`, and `City.cs` were identified as the core entity models.
2.  **Examine Model Properties:** Each identified model class was examined to list its properties. The data type, name, and any associated data annotations (like `[Required]`, `[StringLength]`, or custom attributes) were noted. Based on typical application requirements, the likely purpose of each property was inferred (e.g., `DateOfBirth` for age calculation, `IsMain` for profile picture).
3.  **Identify Navigation Properties:** Within each model, properties of type `ICollection<TEntity>` or single `TEntity` instances were identified as navigation properties, indicating relationships with other models. The type of relationship (one-to-many, many-to-many) was determined by looking at both ends of the potential relationship (e.g., `ICollection<Photo>` in `AppUser` and `AppUser`/`AppUserId` in `Photo` confirms a one-to-many).
4.  **Analyze Custom Validation Attributes:** The `BlazorApp/Models/Validations` directory was inspected to find custom validation logic (`PasswordValidationAttribute`, `EmailValidationAttribute`, `UserNameValidationAttribute`). The names of these classes clearly indicate their purpose, which adds depth to the discussion of data integrity.
5.  **Infer Database Context Role:** Based on the use of EF Core models, the existence and role of a `DbContext` class (typically named `DataContext` and found in a `Data` directory) were inferred. The purpose of `DbSet` properties and the `OnModelCreating` method for configuration were described based on standard EF Core practices and the specific relationships observed (like the composite key for `Like`).
6.  **Review Service Classes:** Service classes like `BlazorApp/Services/DataInitializationService.cs` and `BlazorApp/Services/CityService.cs` were noted as indicators of how these models are used and managed, providing context on features like data seeding or lookup data handling.
7.  **Synthesize Design Decisions:** Based on the observed structure (inheritance from `IdentityUser`, explicit `Like` entity, soft delete flags), common design patterns and the likely rationale behind them (leveraging Identity, flexibility of join tables, soft delete benefits) were articulated.
8.  **Structure and Detail:** The gathered information was organized logically, starting with core entities, detailing their properties and relationships, then moving to the database context, validation, and overall design decisions. Emphasis was placed on explaining the "why" behind certain structures and the technical implications (e.g., how EF Core uses navigation properties, the purpose of `PublicId`).
9.  **Mermaid Diagram Generation:** A class diagram was chosen as the most appropriate visualization for data models and their relationships. The identified entities and relationships were translated into Mermaid syntax, strictly following the specified formatting rules for class diagrams, including relationship types, cardinality, quoted node text/labels, and enum/note syntax, to ensure accurate rendering.
10. **Refinement:** The content was reviewed for accuracy, completeness, clarity, and adherence to length and formatting requirements. Technical terms were used precisely, and explanations were expanded to meet the depth requirement. The Mermaid diagram was double-checked against the formatting rules.