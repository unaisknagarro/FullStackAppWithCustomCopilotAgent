# Copilot Instructions

## Architecture
- Use clean architecture principles to separate concerns and improve maintainability (Domain, Application, Infrastructure, API).
- Follow SOLID principles to ensure that the code is modular, extensible, and easy to test.

## Backend (.NET)
- Use .NET 8
- Use async/await for all asynchronous operations to improve performance and responsiveness.
- Use MediatR for implementing the CQRS pattern to separate read and write operations and improve scalability.
- Use DTOs (never expose entities)

## Frontend (Angular)
- Use standalone components
- Use OnPush change detection strategy to improve performance by reducing unnecessary checks.
- Use RxJS for handling asynchronous data streams and state management.

## Testing
- xUnit + Moq for backend testing
- Jasmine + Karma for frontend testing

