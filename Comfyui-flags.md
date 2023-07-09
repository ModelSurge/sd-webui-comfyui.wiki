## ComfyUI Flags

The ComfyUI extension starts ComfyUI automatically and forwards command line arguments.  
  
For each ComfyUI argument in ComfyUI, use the following mapping in the Webui:
| Original Flag        | Webui Flag                    |
|----------------------|-------------------------------|
| `--[flag]`           | `--comfyui-[flag]`            |

Here are some examples of flag mappings:

| Original Flag        | Webui Flag                    |
|----------------------|-------------------------------|
| `--port`             | `--comfyui-port`              |
| `--listen`           | `--comfyui-listen`            |
| `--disable-xformers` | `--comfyui-disable-xformers`  |
| ...                  | ...                           |

Use the appropriate ComfyUI flag when configuring the extension.