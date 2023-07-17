This is an overview of the custom Webui node bindings added by this extension to your linked ComfyUI installation.  

# Loaders
### Load Webui Checkpoint
This node serves as a reference to the currently loaded Webui checkpoint in ComfyUI.  
  
![ezgif com-video-to-gif(2)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/f594842d-b10c-49e7-bbc3-7c47c019565a)


# Images
### Webui Save Image
This node allows you to save images to the designated folders set up under `Settings > Paths for saving` in the Webui.

![ezgif com-video-to-gif(3)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/69a69fe8-0a2d-4d76-bc7c-61e5da67043b)

> Please note that the behavior of this node aligns with the settings configured in the Webui.  
> If you have specified general paths for images and grids instead of individual ones in the Webui settings, only the `[-grids]` or `[-images]` part of the dropdown selection is relevant.