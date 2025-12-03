# Módulo Auth - Estructura propuesta

/Auth
│
├── Controllers
│   └── AuthController.cs
│
├── Data
│   └── AuthDbContext.cs
│
├── Repositories
│   ├── Interfaces
│   │   └── IUserRepository.cs
│   └── UserRepository.cs
│
├── Services
│   ├── Interfaces
│   │   ├── IAuthService.cs
│   │   └── ITokenService.cs
│   ├── AuthService.cs
│   └── TokenService.cs
│
├── Models
│   ├── Entities
│   │   ├── User.cs
│   │   └── RefreshToken.cs
│   └── Dtos
│       ├── LoginRequest.cs
│       ├── RegisterRequest.cs
│       └── AuthResponse.cs
│
├── Validators
│   ├── LoginRequestValidator.cs
│   └── RegisterRequestValidator.cs
│
├── Helpers
│   └── PasswordHasher.cs
│
├── Settings
│   └── JwtSettings.cs
│
└── Extensions
    └── AuthServiceCollectionExtensions.cs

Notas:
- Separación clara entre DTOs y Entities.
- IUserRepository abstrae persistencia; UserRepository implementa con EF Core.
- RefreshToken es entidad con flags (Expires, Revoked, ReplacedByToken) para seguridad.
- PasswordHasher envuelve Microsoft.AspNetCore.Identity.PasswordHasher<T> para testeo y cambio fácil.
- Validación con FluentValidation.
- JwtSettings se lee desde IConfiguration; en producción cargar secretos desde KeyVault/SecretManager.
- AddAuthModule registra DbContext, servicios, validadores y JwtBearer.