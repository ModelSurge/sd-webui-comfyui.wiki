It is possible to register new [workflow types](https://github.com/ModelSurge/sd-webui-comfyui/wiki/Workflow-Types) from another extension. To do this, you can import the `external_code` module from lib_comfyui

```python
# file extensions/sd-webui-example/scripts/my_extension_script.py:

import importlib

lib_comfyui = importlib.import_module("extensions.sd-webui-comfyui.lib_comfyui.external_code", "external_code")

# new workflows to display in the txt2img and/or img2img tabs
additional_workflow_types = [
    lib_comfyui.WorkflowType(
        base_id="example_workflow",
        display_name="Example Workflow",

        # Remove either "txt2img" or "img2img" if your workflow should only be added to a particular tab
        # The default is both tabs:
        #tabs=("txt2img", "img2img"),

        # The default workflow to load on startup. If user presses CTRL+D in comfyui, it will default to this workflow as well
        # You can also pass a `pathlib.Path` object, the constructor will read the contents of the file right away
        # The default is `"null"`, i.e. do not replace the existing default workflow in comfyui
        #default_workflow = "null",
    ),
    ...
]

# register the workflows with the extension
for workflow_type in additional_workflow_types:
    lib_comfyui.add_workflow_type(workflow_type)
```

*Note that `add_workflow_type()` must be called **before** the gradio interface is created. Otherwise you will get an error.*

This will register new workflows in the gradio interface. Users will have access to a new interface, which they will be able to modify to their taste:

![image](https://github.com/ModelSurge/sd-webui-comfyui/assets/32277961/dd4137cd-f24e-47ed-9970-129bd0e94d29)

For more examples of workflow type registration code, have a look at the registration code for the sd-webui-comfyui extension:
https://github.com/ModelSurge/sd-webui-comfyui/blob/main/lib_comfyui/default_workflow_types.py