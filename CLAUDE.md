# JVGenerator - CodeIgniter Model Generator

## Project Overview

JVGenerator is a PHP-based web application that automatically generates CodeIgniter model classes from SQL Server database schemas. It connects to a SQL Server database, reads table structures, and generates complete CRUD model files that follow CodeIgniter conventions.

**Created by:** @jvinceso
**Technology Stack:** PHP 5+, SQL Server (SQLSRV extension), jQuery, HTML/CSS
**Primary Use Case:** Rapid development of CodeIgniter models from existing database schemas

## Quick Start

1. Configure database connection in `config.ini`
2. Ensure `result/` directory exists (required for generation)
3. Load `index.php` in a web browser
4. Select one or multiple tables from the dropdown
5. Click "Go go go!!!!" to generate models
6. Models are automatically downloaded as `clases_ci.zip`

## Architecture Overview

### Directory Structure

```
generador/
├── index.php                  # Main UI entry point
├── core.generator.php         # Core generation logic (AJAX handler)
├── conexion.php              # Database connection class
├── config.ini                # Database configuration
├── zip.php                   # ZIP download handler
├── zipfile.php               # ZIP file creation utility
├── result/                   # Output directory for generated models
│   └── *_model.php          # Generated model files
├── js/
│   ├── core.generator.js     # Frontend logic
│   └── jquery-1.8.1.min.js   # jQuery library
├── css/
│   └── style.css             # Application styles
├── chosen/                   # Chosen.js dropdown plugin
└── README.txt                # Original project documentation
```

### Key Components

#### 1. **index.php** (Entry Point)
- Displays web interface
- Loads database tables from SQL Server
- Provides multi-select dropdown (using Chosen.js)
- Triggers model generation via AJAX

#### 2. **core.generator.php** (Generation Engine)
Main AJAX handler with two actions:
- `act=c`: Get table columns (for display)
- `act=g`: Generate model classes

**Key Functions:**
- `GenerarClase($nIdTab)`: Generates a single model class
- `GenerarMultiplesClases($array_tablas)`: Batch generation
- `GenerarInserts()`, `GenerarSelects()`, `GenerarUpdates()`, `GenerarDeletes()`: Generate CRUD methods
- `GenerarGetObject()`: Generates object hydration method
- `limpia_directorio()`: Cleans result directory before generation

#### 3. **conexion.php** (Database Layer)
`Db` class provides SQL Server connectivity:
- `consulta_simple($sql)`: Execute simple queries
- `consulta($pa)`: Execute stored procedures
- `setParam()`, `setParamOut1/2/3()`: Parameter handling
- `prepara()`, `ejecuta()`: Prepared statement execution
- `Liberar()`: Resource cleanup

#### 4. **config.ini** (Configuration)
Database connection parameters:
```php
$config['server']   = 'localhost';
$config['dbname']   = 'bdMptIntegradaCI';
$config['username'] = 'sa';
$config['password'] = '123';
$config['ruta']     = 'result';
```

## Generated Model Structure

Each generated model (`{tablename}_model.php`) includes:

### 1. Header & Class Declaration
```php
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');
Class Tablename_model extends CI_Model {
```

### 2. Private Properties
One property per database column:
```php
private $column1 = '';
private $column2 = '';
```

### 3. Constructor
```php
function __construct(){
    parent::__construct();
}
```

### 4. Setters & Getters
For each column:
```php
public function set_columnname($columnname){
    $this->columnname = $columnname;
}
public function get_columnname($columnname){
    return $this->columnname;
}
```

### 5. CRUD Methods
All methods use stored procedures with pattern `USP_XXX_{OPERATION}_{TABLENAME}`:

- **`{tablename}Get()`**: Retrieve single object (uses first column as ID)
- **`{tablename}Ins()`**: Insert new record
- **`{tablename}Qry()`**: Query/Select records
- **`{tablename}Upd()`**: Update record
- **`{tablename}Del()`**: Delete record

**Note:** Methods reference `$this->adampt` - a custom CodeIgniter database adapter (not included in this generator)

## Code Conventions

### Naming Conventions
- **Models:** `{TableName}_model` (PascalCase with _model suffix)
- **Files:** `{tablename}_model.php` (lowercase)
- **Methods:** `{tablename}{Operation}()` (camelCase: `accesoIns()`, `accesoUpd()`)
- **Properties:** `$columnname` (exact column name from database)
- **Setters/Getters:** `set_{columnname}()`, `get_{columnname}()`

### SQL Server Specific
- Uses `sqlsrv_*` functions (PHP SQL Server driver)
- Queries system catalog views:
  - `sys.tables`: Get table list
  - `sys.columns`: Get column definitions
- Excludes system table `sysdiagrams`

### CodeIgniter Patterns
- Models extend `CI_Model`
- BASEPATH security check at file start
- File location comment at end:
  ```php
  /* End of file Tablename_model.php */
  /* Location: ./application/models/~/Tablename_model.php */
  ```

## Development Workflow

### Making Changes to Generation Logic

1. **Modify Generation Functions** in `core.generator.php`:
   - `GenerarInserts()` - Lines 120-136
   - `GenerarSelects()` - Lines 158-173
   - `GenerarUpdates()` - Lines 196-214
   - `GenerarDeletes()` - Lines 176-194
   - `GenerarGetObject()` - Lines 137-157

2. **Template Modifications:**
   - Main class template: Lines 71-99 in `GenerarClase()`
   - Constructor template: Lines 81-82
   - Setter/Getter loops: Lines 84-91

3. **Testing Changes:**
   - Clear `result/` directory
   - Select a test table
   - Generate model
   - Inspect output in `result/` before ZIP download

### Adding New Features

**Common Extensions:**
- Add new CRUD operations: Create new `Generar{Operation}()` function
- Change stored procedure naming: Modify USP prefix in generation functions
- Add validation: Insert in setter methods generation
- Include relationships: Extend `GenerarClase()` to query foreign keys

### Git Workflow

**Current Branch:** `claude/claude-md-misgv4ny59sbe10i-01LpYS1zwzPsP8jaXVFcZZQt`

**Standard Workflow:**
```bash
# Make changes
git add .
git commit -m "descriptive message"
git push -u origin claude/claude-md-misgv4ny59sbe10i-01LpYS1zwzPsP8jaXVFcZZQt
```

**Important:** Always work on feature branches starting with `claude/`

## Important Notes for AI Assistants

### Security Considerations

⚠️ **CRITICAL SECURITY ISSUES** in current code:
1. **SQL Injection:** Table ID parameters not sanitized (Lines 66, 69, 110 in core.generator.php)
2. **Credentials in Code:** Database credentials in `config.ini` (should use environment variables)
3. **Directory Traversal:** No path validation in file operations
4. **No Input Validation:** User inputs not validated before database queries

**When modifying:** Always use parameterized queries and validate inputs.

### Code Quality Notes

1. **Getter Bug:** All getters have unused parameter - should be `public function get_columnname()` not `public function get_columnname($columnname)`

2. **Variable Inconsistency:** Generated methods reference `$this->adampt` but this adapter class is not included in the generator

3. **Unused Code:** `muestraCamposTablas()` and `recorreTablas()` in JS are not actively used

4. **No Error Handling:** Database connection failures not gracefully handled

### When Making Changes

**DO:**
- Test with multiple table types (various column counts, data types)
- Verify generated PHP syntax is valid
- Check that result directory cleanup works
- Preserve Spanish comments/messages (original project language)
- Maintain backward compatibility with existing generated models

**DON'T:**
- Remove the `result/` directory (required for operation)
- Change the CodeIgniter model structure without understanding downstream impact
- Modify `conexion.php` without understanding stored procedure dependencies
- Ignore the Spanish language context of the project

### Common Modification Scenarios

**1. Change Stored Procedure Naming:**
```php
// Current: USP_XXX_I_TableName
// Modify in Generar* functions:
$ins .= '$query = $this->adampt->consulta("USP_XXX_I_'.$NombreTabla.'");';
// Change USP_XXX_I_ to your pattern
```

**2. Add Type Hints:**
Currently no type hints. To add, modify setter/getter generation loops (lines 84-91)

**3. Add PHPDoc Comments:**
Extend generation functions to include docblock templates

**4. Support MySQL:**
Replace `conexion.php` with MySQL equivalent, update table/column queries in `index.php` and `GenerarClase()`

## Dependencies

### PHP Extensions Required
- `sqlsrv`: Microsoft SQL Server driver for PHP
- Standard: `file`, `zip` operations

### Frontend Libraries
- jQuery 1.8.1 (`js/jquery-1.8.1.min.js`)
- Chosen.js (`chosen/chosen.jquery.js`) - Enhanced multi-select dropdowns

### Server Requirements
- PHP 5.0 or higher
- SQL Server access
- Write permissions on `result/` directory

## Future Enhancements (Noted in Code)

From `README.txt` line 15:
- "PRONTO GENERADOR PARA CLASES DESDE MYSQL" (MySQL support coming soon)

From `zipfile.php` line 46:
- Recursive directory support for ZIP generation

## File Reference Guide

| File | Purpose | Lines | Key Functions |
|------|---------|-------|---------------|
| `index.php` | UI | 52 | Display interface, load tables |
| `core.generator.php` | Generator | 216 | All Generar* functions |
| `conexion.php` | Database | 188 | Db class, all query methods |
| `config.ini` | Config | 7 | Database credentials |
| `zip.php` | Download | 17 | Create and serve ZIP |
| `zipfile.php` | Utility | ~100 | ZIP file operations |
| `js/core.generator.js` | Frontend | 68 | AJAX calls, UI events |

## Last Updated

Generated: 2025-12-05
Last Commit: 53e2e41 "Coming soon"
Previous: ff28c54 "Generador de clases(Modelos) para Codeigniter"

---

**For Questions or Issues:** This is a legacy project by @jvinceso. When working with this codebase, respect the original architecture while applying modern best practices for security and code quality.
