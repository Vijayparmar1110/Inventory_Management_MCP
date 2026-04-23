# Inventory Management MCP (Model Context Protocol)

This project is an Inventory Management system built as a Model Context Protocol (MCP) application, featuring a modular, service-oriented architecture. It is designed to manage inventory data, provide database services, and offer tools for inventory operations. The project is organized for maintainability, scalability, and interoperability with MCP-based systems.


## What is MCP?

Model Context Protocol (MCP) is a standard for building interoperable, modular applications that can communicate and share context efficiently. This project leverages MCP principles to ensure extensibility and integration with other MCP-compliant tools and services.

## Project Structure

```
requirements.txt
app/
    __init__.py
    main_web.py
    main.py
    database/
        __init__.py
        db.py
        inventory_data.py
        models.py
    services/
        __init__.py
        client_test.py
        inventory_db_services.py
        inventory_service.py
        test_service.py
    tools/
        __init__.py
        inventory_tools_db.py
        inventory_tools.py
```

### Key Directories and Files
- **app/main.py**: Main entry point for the application.
- **app/main_web.py**: Web interface entry point (if applicable).
- **app/database/**: Database models and data access logic.
- **app/services/**: Business logic and service layer.
- **app/tools/**: Utility scripts and tools for inventory management.
- **requirements.txt**: Python dependencies for the project.

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Inventory_Management_MCP
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   - For the main application:
     ```bash
     python app/main.py
     ```
   - For the web interface (if implemented):
     ```bash
     python app/main_web.py
     ```

**Author:** Vijay V. Parmar
