This is an overview of the custom Webui node bindings added by this extension to your linked ComfyUI installation.  

# Loaders
### Webui Checkpoint
This node serves as a reference to the currently loaded Webui checkpoint in ComfyUI.  
  
![ezgif com-video-to-gif(2)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/f594842d-b10c-49e7-bbc3-7c47c019565a)


# Images
### Webui Save Image
This node allows you to save images to the designated folders set up under `Settings > Paths for saving` in the Webui.

![ezgif com-video-to-gif(3)](https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/69a69fe8-0a2d-4d76-bc7c-61e5da67043b)

> Please note that the behavior of this node aligns with the settings configured in the Webui.  
> If you have specified general paths for images and grids instead of individual ones in the Webui settings, only the `-grids` or `-images` part of the dropdown selection is relevant.

# Webui Pipeline
### Postprocess From Webui/Postprocess To Webui
These nodes allow you to run ComfyUI workflows under either the txt2img or img2img tabs after each generation. 
  
<img src="https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/e96135f5-13b6-4e90-adcf-6f8f966e642d" width="50%"></img>

This is the default workflow that does nothing:
  
<img src="https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/e6b36a1c-fb74-44ca-ad93-f6d21c6dca04" width="50%"></img>
  
The `Postprocess From Webui` node returns the image that the Webui generated. The `Postprocess To Webui` node accepts an image, saves it, and displays it in the viewport. You can have as many of either of these nodes as you want in your workflow (just keep in mind that an additional image is saved every time you connect a `Postprocess To Webui` node to your workflow). 
  
<img src="https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/7898a9ee-0337-4b14-a5f4-652eee896499" width="50%"></img>

The `Postprocess From Webui` node acts as a reference to the same last generated batch (controlled by the "batch size" slider in the generation parameters of the webui). You can use as many as you want to help manage your workflow routing, for example.  

<img src="https://github.com/ModelSurge/sd-webui-comfyui/assets/34081873/703139b7-cef3-41c4-813a-a1988a93d6c6" width="50%"></img>
