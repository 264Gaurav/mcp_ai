## initialise uv
uv init


## create v. env. 
uv venv

## activate v.env
.venv\Scripts\activate

## to add mcp cli to use fast mcp cli
uv add "mcp[cli]"



## to run the mcp server we created
uv run mcp dev server/weather.py

#### This will result : 
 Starting MCP inspector...

 ⚙️ Proxy server listening on localhost:6277



## adding to claude or clients
uv run mcp install server/weather.py

#### This will result : 
Added server 'weather' to Claude config 

Successfully installed weather in Claude app    ---> Thus our weather server is now connected to claude where we can ask qus like - "What is the weather alerts in CA" ---> It will call the mcp server and will show results.

## To connect with cursor or any other -> use the config file of claude(Developer)
get server config from ---> claude_desktop_config file

e.g., 
"weather": {
      "command": "C:\\Users\\gaura\\AppData\\Local\\Programs\\Python\\Python313\\Scripts\\uv.EXE",
      "args": [
        "run",
        "--with",
        "mcp[cli]",
        "mcp",
        "run",
        "C:\\Users\\gaura\\OneDrive\\Desktop\\AI projects\\mcp_project\\server\\weather.py"
      ]
    }


    And use it in claude ---> MCP ---> mcp config.json



## mcp use : Connect to MCP servers directly without an AI agent for programmatic tool access.(custom server calling and use with LLM)

### install the package
uv add mcp-use


### create a file "weather.json" and keep the given config data in it to connect the local LLMs to mcp server
{
  "mcpServers": {
    "weather": {
      "command": "C:\\Users\\gaura\\AppData\\Local\\Programs\\Python\\Python313\\Scripts\\uv.EXE",
      "args": [
        "run",
        "--with",
        "mcp[cli]",
        "mcp",
        "run",
        "C:\\Users\\gaura\\OneDrive\\Desktop\\AI projects\\mcp_project\\server\\weather.py"
      ]
    }
  }
}








# References : 
## Fast mcp : https://github.com/jlowin/fastmcp -- to create mcp server and connect the server to differenct clients like claude,cursor etc.
## mcp use : https://github.com/mcp-use/mcp-use -- Connect to MCP servers directly without an AI agent for programmatic tool access.(custom server calling and use)