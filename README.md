markdown

\# github-mcp-server



A custom MCP (Model Context Protocol) server that connects to the GitHub REST API, letting an AI assistant list repositories, read issues, and create issues directly.



Built as a hands-on learning project to understand how MCP servers work under the hood — no wrapper libraries, direct HTTP requests via `httpx`.



\## Tools



\- \*\*`list\_repos()`\*\* — lists all repositories (public and private) the authenticated user has access to

\- \*\*`get\_issues(owner, repo\_name)`\*\* — gets issues (open and closed) for a specific repository, distinguishing real issues from Pull Requests

\- \*\*`get\_all\_issues()`\*\* — gets issues across all accessible repositories in one call

\- \*\*`create\_issue(owner, repo\_name, title, body)`\*\* — creates a new issue in a specific repository



\## Tech Stack



\- Python 3.14

\- \[MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) (FastMCP)

\- `httpx` — async HTTP client for GitHub REST API calls

\- `python-dotenv` — environment variable management



\## Setup



1\. Clone this repository

2\. Install dependencies:



pip install -r requirements.txt



3\. Create a `.env` file with a GitHub fine-grained personal access token:



GITHUB\_TOKEN=your\_token\_here



&#x20;  Required permissions: \*\*Contents\*\* (Read-only), \*\*Issues\*\* (Read and write)

4\. Run the server:



python server.py





\## Related



Companion project: \[weather-mcp-server](https://github.com/Lilli-Ai/weather-mcp-server) — a simpler first MCP server built while learning the basics.

