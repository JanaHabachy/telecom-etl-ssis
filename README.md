# Telecom ETL Pipeline — SSIS

An end-to-end ETL solution built with SQL Server Integration Services (SSIS)
to load and transform telecom data into a structured data warehouse.

## 📦 Packages

| Package | Description |
|---|---|
| `Load Data.dtsx` | Loads raw telecom data from flat files into staging tables |
| `Load Data 1.dtsx` | Transforms and moves data from staging to the final schema |

## 🛠️ Tech Stack

- **SSIS** (SQL Server Integration Services)
- **SQL Server**
- **Visual Studio 2022** (SSDT)

## 🚀 How to Run

1. Open `Integration Services Telecom ETL.slnx` in Visual Studio
2. Update connection managers to point to your SQL Server instance
3. Build the solution and deploy the `.ispac` to your SSIS catalog
   or run packages directly in Visual Studio

## 📁 Project Structure

\`\`\`
├── Integration Services Telecom ETL.slnx   # Solution file
└── Integration Services Telecom ETL/
    ├── Load Data.dtsx                       # Package 1
    ├── Load Data 1.dtsx                     # Package 2
    ├── Project.params                       # Project parameters
    └── Integration Services Telecom ETL.dtproj
\`\`\`