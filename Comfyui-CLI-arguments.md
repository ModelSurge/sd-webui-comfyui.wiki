The ComfyUI extension starts ComfyUI automatically and forwards command line arguments.  
  
For each ComfyUI argument, use the following mapping in the Webui:
| Original Argument    | Webui Argument                |
|----------------------|-------------------------------|
| `--[arg]`            | `--comfyui-[arg]`             |

Here are some examples of command line argument mappings:

| Original Argument    | Webui Argument                |
|----------------------|-------------------------------|
| `--port`             | `--comfyui-port`              |
| `--listen`           | `--comfyui-listen`            |
| `--disable-xformers` | `--comfyui-disable-xformers`  |
| ...                  | ...                           |

Use the appropriate ComfyUI argument when configuring the extension.