{
  "description": "Complete Test Suite for Virtual DataStore API",
  "version": "1.0.0",
  "baseUrl": "http://localhost:8080/api/virtual-datastore",
  "testSuites": [
    {
      "name": "Store Management",
      "file": "test-data/store-management.json",
      "description": "Test cases for creating, listing, and deleting virtual stores"
    },
    {
      "name": "Entity Definition Management", 
      "file": "test-data/entity-definition.json",
      "description": "Test cases for registering, retrieving, and deleting entity definitions"
    },
    {
      "name": "Entity CRUD Operations",
      "file": "test-data/entity-crud.json", 
      "description": "Test cases for Create, Read, Update, Delete operations on entities"
    },
    {
      "name": "Import and Query Operations",
      "file": "test-data/import-query.json",
      "description": "Test cases for importing data from JSON/URL and querying with filters"
    },
    {
      "name": "Aggregation Operations",
      "file": "test-data/aggregation.json",
      "description": "Test cases for joining and aggregating data across multiple entities"
    }
  ],
  "usage": {
    "description": "How to use these test files",
    "steps": [
      "1. Start the Virtual DataStore application",
      "2. Use Postman, curl, or any HTTP client to execute the test cases",
      "3. Run tests in order as some depend on prerequisites",
      "4. Check responses against expected results",
      "5. Modify test data as needed for your specific use case"
    ],
    "tools": [
      "Postman Collection",
      "curl commands", 
      "REST Client (VS Code)",
      "Insomnia",
      "Custom test runner"
    ]
  },
  "exampleCurlCommands": {
    "createStore": "curl -X POST http://localhost:8080/api/virtual-datastore/stores -H 'Content-Type: application/json' -d '{\"name\": \"test-store\"}'",
    "registerEntity": "curl -X POST http://localhost:8080/api/virtual-datastore/stores/test-store/entities -H 'Content-Type: application/json' -d '{\"entityName\": \"Product\", \"properties\": {\"name\": {\"type\": \"string\", \"nullable\": false}}}'",
    "createEntity": "curl -X POST http://localhost:8080/api/virtual-datastore/stores/test-store/entities/Product/data -H 'Content-Type: application/json' -d '{\"name\": \"iPhone\", \"price\": \"999.99\"}'",
    "loadAllEntities": "curl -X GET http://localhost:8080/api/virtual-datastore/stores/test-store/entities/Product/data",
    "queryEntities": "curl -X POST http://localhost:8080/api/virtual-datastore/stores/test-store/entities/Product/query -H 'Content-Type: application/json' -d '{\"name\": \"iPhone\"}'"
  },
  "notes": [
    "All test data uses realistic examples (e-commerce scenario)",
    "UUIDs are generated automatically by the system",
    "Some tests depend on prerequisites - run them in order",
    "Error cases are included to test API robustness",
    "Filter queries use simple key-value matching",
    "Aggregation tests demonstrate cross-entity joins"
  ]
}
