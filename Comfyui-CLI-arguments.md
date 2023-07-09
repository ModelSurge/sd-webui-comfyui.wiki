## ComfyUI CLI arguments

The ComfyUI extension starts ComfyUI automatically and forwards command line arguments.  
  
For each ComfyUI argument, use the following mapping in the Webui:
| Original Flag        | Webui Flag                    |
|----------------------|-------------------------------|
| `--[flag]`           | `--comfyui-[flag]`            |

Here are some examples of command line argument mappings:

| Original Flag        | Webui Flag                    |
|----------------------|-------------------------------|
| `--port`             | `--comfyui-port`              |
| `--listen`           | `--comfyui-listen`            |
| `--disable-xformers` | `--comfyui-disable-xformers`  |
| ...                  | ...                           |

Use the appropriate ComfyUI argument when configuring the extension.