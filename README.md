
# go-api-gateway: A Simple API Gateway in Go 
This project implements a basic **API Gateway service** written in **Go**. It acts as a reverse proxy, forwarding requests to backend services based on configuration.

### Features 

- **Routing:** Routes incoming requests to backend services based on URL paths.
- **Service Registration:** Allows configuration of backend services with details like base URL and routes.
- **Authentication (placeholder):** Includes a placeholder function for implementing authentication checks.
- **Configuration Management:** Loads configuration from a YAML file using the `viper` library.
- **Rate Limiting:** Prevents excessive requests from a client IP to a particular service within a configurable window.
- **Logging**: Logs messages for service registration, request proxying, and errors.

### Getting Started

**Running the API Gateway:**

Clone the repository:

    git clone https://github.com/your-username/go-api-gateway.git

Navigate to the project directory:

    cd go-api-gateway

Build and run the service:

    go run .

**Backend Services:**

Backend services are registered in the configuration with their base URL and a list of routes. The routes define path mappings within the API Gateway that should be forwarded to the corresponding backend service paths. ➡️

### Development ️

This is a basic example, and further development can be done to enhance functionalities. Here are some potential areas for improvement:

-   **API Versioning:** Implement support for different API versions.
-   **Metrics and Monitoring:** Collect and expose metrics on API usage and backend service performance.
-   **Error Handling:** Implement more robust error handling for informative responses in different error scenarios.
-   **Testing:** Add unit and integration tests for better code coverage.

### License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).