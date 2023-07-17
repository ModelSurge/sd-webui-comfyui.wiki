This is an overview of the custom webui node bindings that this extension adds to your linked ComfyUI installation. 

# loaders
### Load Webui Checkpoint
This node is just a reference to your currently loaded webui checkpoint.  
  
![ezgif com-video-to-gif(2)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/f594842d-b10c-49e7-bbc3-7c47c019565a)


# images
### Webui Save Image
This node is for saving images in either of the folders that are setup under `Settings > Path for saving` in the webui.  

![ezgif com-video-to-gif(3)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/69a69fe8-0a2d-4d76-bc7c-61e5da67043b)

Note that the behaviour of this node is consistent with the webui's settings.  
If you have specified a general path instead of the individual ones for your images in the webui settings, only the `[-grids]` or `[-images]` part of the dropdown matter. 