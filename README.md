# Trino MCP Server

A production-ready Model Context Protocol (MCP) server that provides secure, read-only access to Trino databases. Perfect for data engineers and analysts who want to leverage AI tools (like Cursor) to query and explore Trino databases.

## 🚀 Quick Start

Get up and running in 5 minutes:

1. **Prerequisites**: Cursor IDE, access to a Trino server, and either Docker **or** Python 3.11+
2. **Run**: Build the Docker image, **or** install deps with `pip install -r requirements.txt` (see [Local Python](#local-python-without-docker))
3. **Configure**: Add the MCP server to Cursor (`mcp.json`) — Docker, plain Python, or `uv`
4. **Test**: Ask Cursor to "show me all catalogs in Trino"

See [Installation](#installation) for detailed platform-specific instructions.

## 📋 Features

### Core Capabilities

- ✅ **Read-Only Safety**: All write operations (INSERT, UPDATE, DELETE, etc.) are blocked
- ✅ **Query Execution**: Execute SELECT, SHOW, DESCRIBE, EXPLAIN queries
- ✅ **Database Exploration**: List catalogs, schemas, tables, and columns
- ✅ **Data Sampling**: Preview table data with configurable limits
- ✅ **Table Statistics**: Get row counts and column statistics
- ✅ **Optional Authentication**: Support for password-based authentication
- ✅ **Health Checks**: Built-in connection testing tool
- ✅ **PII Masking**: Automatic detection and masking of sensitive data (emails, phones, addresses, etc.)

### Available Tools

| Tool | Description |
|------|-------------|
| `execute_query` | Execute read-only SQL queries (SELECT, SHOW, DESCRIBE only) |
| `show_catalogs` | List all available catalogs in Trino |
| `show_schemas` | Show all schemas in a specific catalog |
| `show_tables` | List all tables in a schema |
| `describe_table` | Get the structure and column details of a table |
| `show_columns` | Show detailed column information for a table |
| `get_table_stats` | Get statistics about a table including row count |
| `sample_table` | Get a sample of rows from a table (default 10, max 100) |
| `test_connection` | Test connection to Trino and get server information |

## 🎯 Use Cases

### For Data Engineers

- **Database Exploration**: Quickly discover available catalogs, schemas, and tables
- **Schema Analysis**: Understand table structures and relationships
- **Data Quality Checks**: Sample data and check statistics before running full queries
- **Query Development**: Test and refine SQL queries with AI assistance

### For Data Analysts

- **Ad-Hoc Analysis**: Run analytical queries without writing complex SQL
- **Data Discovery**: Explore datasets and understand their structure
- **Quick Insights**: Get table statistics and sample data for rapid analysis
- **Report Generation**: Use AI to generate queries for common reporting needs

## Installation

### Prerequisites

Before you begin, ensure you have:

1. **Docker Desktop** *or* **Python 3.11+**
   - Docker: [Download Docker Desktop](https://www.docker.com/products/docker-desktop/) — verify with `docker --version`
   - Python (no Docker): `python3 --version`, then `pip install -r requirements.txt` (see [Local Python](#local-python-without-docker))

2. **Cursor IDE** installed
   - [Download Cursor](https://cursor.sh/)
   - Ensure MCP Toolkit is enabled in settings

3. **Trino Server** access
   - A running Trino server (local or remote)
   - Connection details (host, port, user, catalog, schema)
   - Network access to the Trino server

### Step 1: Clone or Download

```bash
git clone https://github.com/dikshantks/trino-mcp-server.git
cd trino-mcp-server
```

Or download and extract the project files.

### Step 2: Build Docker Image

```bash
docker build -t trino-mcp-server:latest .
```

Verify the image was created:

```bash
docker images | grep trino-mcp-server
```

### Step 3: Configure Environment Variables

The server uses environment variables for configuration. You'll set these when configuring Cursor MCP.

**Required Variables:**
- `TRINO_HOST`: Trino server hostname (default: `host.docker.internal`)
- `TRINO_PORT`: Trino server port (default: `8088`)
- `TRINO_USER`: Trino username (default: `trino`)
- `TRINO_CATALOG`: Default catalog name (default: `tpch`)
- `TRINO_SCHEMA`: Default schema name (default: `tiny`)

**Optional Variables:**
- `TRINO_PASSWORD`: Password for authentication (if required)
- `TRINO_USE_HTTPS`: Use HTTPS instead of HTTP (`true`/`false`, default: `false`)
- `LOG_LEVEL`: Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`, default: `INFO`)

## 💻 Platform-Specific Setup

### Windows

#### 1. Install Docker Desktop

1. Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
2. Install and start Docker Desktop
3. Enable WSL 2 backend (recommended) if prompted

#### 2. Build the Image

Open PowerShell or Command Prompt:

```powershell
cd path\to\trino-mcp-server
docker build -t trino-mcp-server:latest .
```

#### 3. Configure Cursor MCP

1. Open Cursor Settings (Ctrl+,)
2. Navigate to **MCP** or search for "MCP"
3. Open the MCP configuration file:
   ```
   %APPDATA%\Cursor\mcp.json
   ```
4. Add the Trino MCP server configuration (see [Cursor MCP Integration](#-cursor-mcp-integration))

### Linux

#### 1. Install Docker

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
```

#### 2. Build the Image

```bash
cd trino-mcp-server
docker build -t trino-mcp-server:latest .
```

#### 3. Configure Cursor MCP

1. Open Cursor Settings
2. Navigate to **MCP**
3. Open the MCP configuration file:
4. Add the Trino MCP server configuration

#### Linux-Specific Configuration


#### Common Linux Issues

- **Permission denied**: Add user to docker group (see above)
- **host.docker.internal not working**: Use `--network host` or `--add-host` flag
- **Firewall blocking**: Check firewall rules for Docker

### macOS

#### 1. Install Docker Desktop

1. Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
2. Install and start Docker Desktop
3. Verify installation: `docker --version`

#### 2. Build the Image

Open Terminal:

```bash
cd path/to/trino-mcp-server
docker build -t trino-mcp-server:latest .
```

#### 3. Configure Cursor MCP

1. Open Cursor Settings (Cmd+,)
2. Navigate to **MCP**
3. Open the MCP configuration file:
   ```
   ~/cursor/mcp.json
   ```
4. Add the Trino MCP server configuration

## 🔌 Cursor MCP Integration

### Step-by-Step Configuration

1. **Open Cursor Settings**
   - Go to File → Preferences → Settings

2. **Navigate to MCP Settings**
   - Search for "MCP" in settings
   - Or manually navigate to the MCP configuration file (see platform-specific paths above)

3. **Edit Configuration File**
   - Open the `mcp.json` file
   - Add the Trino MCP server configuration

  ```json
   $ /.cursor/mcp.json
    {
     "mcpServers": {
        "trino": {
          "command": "docker",
          "args": [
            "run", "-i", "--rm",
            "--network", "host",
            "-e", "TRINO_HOST=localhost",
            "-e", "TRINO_PORT=8088",
            "-e", "TRINO_USER=trino",
            "-e", "TRINO_CATALOG=iceberg",
            "-e", "TRINO_SCHEMA=tiny",
            "trino-mcp-test:latest"
          ]
        }
      }
    }

   ```

4. **Restart Cursor**
   - Fully quit and restart Cursor to load the new configuration

5. **Test Connection**
   - Open a chat in Cursor
   - Ask: "Show me all catalogs in Trino"
   - The AI should use the Trino MCP tools

### Configuration Examples

#### Basic Configuration (Local Trino)

```json
{
  "mcpServers": {
    "trino": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "TRINO_HOST=host.docker.internal",
        "-e", "TRINO_PORT=8088",
        "-e", "TRINO_USER=trino",
        "-e", "TRINO_CATALOG=tpch",
        "-e", "TRINO_SCHEMA=tiny",
        "trino-mcp-server:latest"
      ]
    }
  }
}
```

#### With Authentication

```json
{
  "mcpServers": {
    "trino": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "TRINO_HOST=host.docker.internal",
        "-e", "TRINO_PORT=8088",
        "-e", "TRINO_USER=admin",
        "-e", "TRINO_PASSWORD=your_password_here",
        "-e", "TRINO_CATALOG=my_catalog",
        "-e", "TRINO_SCHEMA=my_schema",
        "trino-mcp-server:latest"
      ]
    }
  }
}
```

#### Remote Trino via SSH Tunnel

First, establish SSH tunnel in a separate terminal:

```bash
ssh -L 8088:localhost:8088 user@trino-server-host
```

Then use this configuration:

```json
{
  "mcpServers": {
    "trino": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "--network", "host",
        "-e", "TRINO_HOST=localhost",
        "-e", "TRINO_PORT=8088",
        "-e", "TRINO_USER=trino",
        "-e", "TRINO_CATALOG=tpch",
        "-e", "TRINO_SCHEMA=tiny",
        "trino-mcp-server:latest"
      ]
    }
  }
}
```

#### HTTPS Connection

```json
{
  "mcpServers": {
    "trino": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "TRINO_HOST=trino.example.com",
        "-e", "TRINO_PORT=8443",
        "-e", "TRINO_USER=trino",
        "-e", "TRINO_USE_HTTPS=true",
        "-e", "TRINO_CATALOG=tpch",
        "-e", "TRINO_SCHEMA=tiny",
        "trino-mcp-server:latest"
      ]
    }
  }
}
```

#### Local Python (without Docker)

You can run the MCP server directly with Python instead of Docker. Install dependencies once, then point Cursor at `trino_server.py`.

**1. Install dependencies**

```bash
cd /path/to/trino-mcp-server
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2. Cursor `mcp.json` — plain Python**

Replace `/path/to/trino-mcp-server` with your clone path (and use the venv’s `python` if you prefer not to activate it globally):

```json
{
  "mcpServers": {
    "trino": {
      "command": "/path/to/trino-mcp-server/.venv/bin/python",
      "args": [
        "/path/to/trino-mcp-server/trino_server.py"
      ],
      "env": {
        "TRINO_HOST": "your-trino-host",
        "TRINO_PORT": "443",
        "TRINO_USER": "your-user",
        "TRINO_PASSWORD": "your-password",
        "TRINO_USE_HTTPS": "true"
      }
    }
  }
}
```

On Windows, use the venv interpreter path like:

```text
C:\\path\\to\\trino-mcp-server\\.venv\\Scripts\\python.exe
```

**Optional: same setup with `uv`**

If you use [uv](https://github.com/astral-sh/uv), you can skip creating a venv and let `uv` install deps on the fly:

```json
{
  "mcpServers": {
    "trino": {
      "command": "uv",
      "args": [
        "run",
        "--no-project",
        "--python",
        "3.11",
        "--with-requirements",
        "/path/to/trino-mcp-server/requirements.txt",
        "--with",
        "mcp[cli]<2",
        "python",
        "/path/to/trino-mcp-server/trino_server.py"
      ],
      "env": {
        "TRINO_HOST": "your-trino-host",
        "TRINO_PORT": "443",
        "TRINO_USER": "your-user",
        "TRINO_PASSWORD": "your-password"
      }
    }
  }
}
```

Use the full path to `uv` if it is not on Cursor’s `PATH` (for example `/opt/homebrew/bin/uv` on Apple Silicon macOS). Plain Python (above) works the same way without `uv`.

### Verifying the Connection

1. **Check MCP Server Status**
   - Look for MCP server status in Cursor's status bar
   - Or check Cursor's MCP panel (if available)

2. **Test with a Simple Query**
   - Ask Cursor: "Test the Trino connection"
   - Or: "Show me all catalogs in Trino"
   - The AI should successfully use the MCP tools

3. **Check Logs** (if issues occur)
   - Docker logs: `docker ps` to find container, then `docker logs <container-id>`
   - Cursor logs: Check Cursor's developer console

## ⚙️ Configuration Reference

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `TRINO_HOST` | Yes | `host.docker.internal` | Trino server hostname |
| `TRINO_PORT` | Yes | `8088` | Trino server port |
| `TRINO_USER` | Yes | `trino` | Trino username |
| `TRINO_CATALOG` | Yes | `tpch` | Default catalog name |
| `TRINO_SCHEMA` | Yes | `tiny` | Default schema name |
| `TRINO_PASSWORD` | No | - | Password for authentication (if required) |
| `TRINO_USE_HTTPS` | No | `false` | Use HTTPS instead of HTTP |
| `LOG_LEVEL` | No | `INFO` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `PII_MASKING_ENABLED` | No | `true` | Enable PII masking to redact sensitive data |
| `PII_MASK_STYLE` | No | `partial` | Masking style: `full` or `partial` |
| `PII_MASKED_COLUMNS` | No | - | Additional column names to always mask (comma-separated) |
| `PII_ALLOWED_COLUMNS` | No | - | Column names to never mask (comma-separated, overrides auto-detection) |

### PII Masking

The server includes a configurable PII masking feature to prevent sensitive data from being exposed to the LLM:

**How it works:**
1. **Column-Name Detection**: Automatically detects columns with names like `email`, `phone`, `address`, `aadhaar`, `pan`, etc.
2. **Content Scanning**: Scans cell values for patterns that look like PII (emails, phone numbers, credit cards, etc.)
3. **Smart Masking**: Masks data while preserving format context (e.g., `j***n@g***.com` for emails)

**Configuration:**
- `PII_MASKING_ENABLED=true` - Enable masking (off by default)
- `PII_MASK_STYLE=partial` - Show partial characters for context, or `full` for complete redaction
- `PII_MASKED_COLUMNS=custom_field,secret_data` - Force masking on specific columns
- `PII_ALLOWED_COLUMNS=order_email,system_phone` - Skip masking on specific columns

**Detected PII Types:**
- Email addresses
- Phone numbers (international and Indian formats)
- IP addresses
- Credit card numbers
- Indian Aadhaar numbers
- Indian PAN numbers
- Names, addresses, and other personal identifiers

**Example output with masking:**
```
| email           | phone        | name    |
|-----------------|--------------|---------|
| j***n@g***.com  | ***-***-4567 | J***n   |

[PII Masking Active] Masked columns: email (email), phone (phone), name (personal)
```

### Authentication

The server supports optional password-based authentication:

- **No Authentication**: If `TRINO_PASSWORD` is not set, connections use no authentication
- **Basic Authentication**: If `TRINO_PASSWORD` is set, BasicAuth is used
- **HTTPS**: Set `TRINO_USE_HTTPS=true` for secure connections

### Network Configuration

**Local Trino Server:**
- Use `host.docker.internal` as `TRINO_HOST` (Windows/macOS)
- On Linux, use `--network host` or `--add-host` flag

**Remote Trino Server:**
- Use SSH tunnel: `ssh -L 8088:localhost:8088 user@host`
- Set `TRINO_HOST=localhost` and use `--network host`
- Or use direct connection with proper firewall rules

## 📖 Usage Examples

### Basic Database Exploration

```
User: Show me all catalogs in Trino
AI: [Uses show_catalogs tool]

User: What schemas are in the tpch catalog?
AI: [Uses show_schemas tool with catalog="tpch"]

User: List all tables in tpch.tiny
AI: [Uses show_tables tool]
```

### Table Analysis

```
User: Describe the customer table structure
AI: [Uses describe_table tool]

User: Show me 5 sample rows from the orders table
AI: [Uses sample_table tool with limit=5]

User: Get statistics for the lineitem table
AI: [Uses get_table_stats tool]
```

### Query Execution

```
User: Run this query: SELECT COUNT(*) FROM tpch.tiny.customer
AI: [Uses execute_query tool]

User: Show me the top 10 customers by order count
AI: [Uses execute_query with a JOIN query]
```

### Data Engineering Workflows

```
User: Help me explore the sales database
AI: [Uses multiple tools: show_catalogs, show_schemas, show_tables]

User: What's the schema of the transactions table?
AI: [Uses describe_table tool]

User: Check if the transactions table has any data
AI: [Uses get_table_stats tool]
```

## 🔧 Troubleshooting

### Connection Issues

**Problem**: Cannot connect to Trino server

**Solutions**:
1. Verify Trino server is running:
   ```bash
   curl http://localhost:8088/v1/info
   ```

2. Check environment variables are correct:
   - `TRINO_HOST` matches your Trino server address
   - `TRINO_PORT` matches your Trino server port
   - `TRINO_USER` is valid

3. For Docker networking:
   - Windows/macOS: Use `host.docker.internal`
   - Linux: Use `--network host` or `--add-host=host.docker.internal:host-gateway`

4. Check firewall rules and network connectivity

**Problem**: Connection works locally but not in Docker

**Solutions**:
- Use `host.docker.internal` instead of `localhost`
- On Linux, add `--add-host=host.docker.internal:host-gateway`
- Or use `--network host` mode

### Cursor MCP Integration Issues

**Problem**: MCP server not appearing in Cursor

**Solutions**:
1. Verify JSON syntax in configuration file
2. Check Docker image exists: `docker images | grep trino-mcp-server`
3. Test Docker run manually:
   ```bash
   docker run -i --rm -e TRINO_HOST=host.docker.internal -e TRINO_PORT=8088 trino-mcp-server:latest
   ```
4. Fully restart Cursor (not just reload window)
5. Check Cursor logs for errors

**Problem**: Tools not working in Cursor

**Solutions**:
1. Use the `test_connection` tool to verify connectivity
2. Check Docker container logs
3. Verify environment variables are set correctly
4. Ensure Trino server is accessible from Docker container

### Query Execution Issues

**Problem**: Query execution fails

**Solutions**:
1. Verify query is read-only (SELECT, SHOW, DESCRIBE only)
2. Check table/schema/catalog names are correct
3. Verify user has read permissions
4. Check Trino server logs for detailed errors

**Problem**: "Only read-only queries are allowed" error

**Solutions**:
- The server blocks all write operations for safety
- Use only SELECT, SHOW, DESCRIBE, EXPLAIN, WITH queries
- Check query doesn't contain INSERT, UPDATE, DELETE, etc.

### Authentication Issues

**Problem**: Authentication failed

**Solutions**:
1. Verify `TRINO_USER` is correct
2. Check `TRINO_PASSWORD` is set correctly (if required)
3. Verify user has read permissions on the catalog
4. Check Trino server authentication configuration

### Docker Issues

**Problem**: Docker build fails

**Solutions**:
1. Check Docker is running: `docker ps`
2. Verify Dockerfile syntax
3. Check internet connection (for downloading dependencies)
4. Try rebuilding: `docker build --no-cache -t trino-mcp-server:latest .`

**Problem**: Container exits immediately

**Solutions**:
1. Check logs: `docker logs <container-id>`
2. Verify environment variables are set
3. Test connection manually
4. Check Trino server is accessible

## 🛠️ Development

### Local Development Setup

1. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Set environment variables**:
   ```bash
   export TRINO_HOST="localhost"
   export TRINO_PORT="8088"
   export TRINO_USER="trino"
   export TRINO_CATALOG="tpch"
   export TRINO_SCHEMA="tiny"
   ```

3. **Run server directly**:
   ```bash
   python trino_server.py
   ```

4. **Test MCP protocol**:
   ```bash
   echo '{"jsonrpc":"2.0","method":"tools/list","id":1}' | python trino_server.py
   ```

### Adding New Tools

1. Add function to `trino_server.py`
2. Decorate with `@mcp.tool()`
3. Ensure it validates queries for read-only access (if executing queries)
4. Add comprehensive docstring
5. Test locally
6. Rebuild Docker image

### Code Style

- Follow PEP 8 Python style guide
- Use type hints for all functions
- Add docstrings with examples
- Keep functions focused and single-purpose

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📚 Additional Resources

- [Trino Documentation](https://trino.io/docs/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Cursor Documentation](https://cursor.sh/docs)


**Happy Querying!** 🚀
