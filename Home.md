**Adding the plugin to your project:**

> In your project folder move the EasyFootPrints folder into the Plugins folder located at /MyProject/Plugins . If you don't have a Plugins folder, create it.
> In the UE4 Editor go to Edit -> Plugins and make sure the plugin is turned on.

**Adding the FootPrint Component to your character**
>  The plugin is designed as a component which needs a character to be attached to. To add it to your character do the following :  
> Open your character blueprint. Click on "Add Component" and search for FootPrint.
> This is how it looks like
> ![Add_Component](/uploads/9fad4256092cce9351389946cc5b2727/Add_Component.png) 


**Customize the FootPrint Component:**
> Once you have the FootPrint Component added to your character you have several options to customize it. Open the component details panel by clicking onto the FootPrint Component.
> The details panel will be shown on the right side. When hovering over the parameters a short description text explains their usage. For further details read below.
> 
> ![Component_Details](/uploads/020240532e91a0b6999f178cc4a1577a/Component_Details.png)

<details>
<summary> <b> Parameter Details </b> </summary>

<b> Bone Names: </b> This is an array of bone names. Specify here all bones that should be kept track of - therefore you currently need a character with a skeleton. Bone names can be found inside the skeletal view of your character.
<br>
<br>
<b> Pollution Foot Print Material: </b> The material that is used when creating Pollution FootPrints. EasyFootPrints provides a default one for human foot prints. Note that if you have a non-human character you want to change this. In this case have a look inside the default material.
<br>
<br>
<b> Material To Draw On Render Target: </b> This material determines the shape of footprints that deform the landscape. In the picture above "M_Spot" is used which is a simple circle. EasyFootPrints provides a default shape for human foot prints. Note that if you have a non-human character you need to change this. The easiest way is to duplicate the default human foot print material and replacing the texture that is used inside it.
<br>
<br>
<b> Components: </b> The functionality of the plugin is realised inside components. If you like to change a specific functionality e.g. how sound is played, then you can define your own component that inherits from abstract sound component and replace the default one. For more details see below.
  
</details>
<br>
<br>

**Define when the plugin should be called:**
> For characters the plugin should be called when a specified foot touches the ground. When that happens an event should be called that will call the Create FootPrint method of EasyFootPrints. This event can be defined in the following way:
> 
> *  In your character blueprint create a new custom event and name it "Foot Down". This event should call the "Create 2D FootPrint" function from the FootPrint Component.

> ![Foot_Down_Event](/uploads/8c6f1efd51c05ff347a8f7fa1f520a5e/Foot_Down_Event.png)


> *  Open your run/walk animation and search for a frame when a foot touches the ground. Create a new notify and name it "FootDown"
> *  Repeat for all feet, those should call the same notify defined above. The plugin will determine which foot is touching the ground

> ![Create_Notify](/uploads/e63efc36064fbd91550f41edd55ccd1b/Create_Notify.png)

> *  Now switch to your animation blueprint. Add the Anim Notify Event "AnimNotify_FootDown". This should call your FootDown event defined in your character. Therefore you need a reference to your character this can be done like shown in the example. Note that your cast might look different - depending on your character. 

> ![AnimNotify_call_FootDown_Event](/uploads/611c52175260b0b10e0272f168f74c59/AnimNotify_call_FootDown_Event.png)


**Create a landscape material:** 
> For creating a landscape material you need to create a material instance of the provided Master Material.
> * Navigate to the Master Material located at /EasyFootPrintsContent/Materials 
> * Right-click on the master material and select Create Material Instance
> * Open the created material instance and fill in the required parameters, make sure to click on "Params" in the toolbar at the top to see all parameters
> * RenderTarget : Every material instance needs its own RenderTarget. To create one click on the drop down menu and select " Render Target" under create new asset.

> ![create_render_target](/uploads/498c708520612cb660d6488cecfff72c/create_render_target.png)

> * Depth : Determines how deep your footprints will be
> * EmissiveColorMultiplier : Determines how much light will be emitted by your material
> * PollutionScale : Determines how fast a foot will get polluted when walking through the material
> * Scale : Legacy - ToDo: Remove
> * TesselationHeight : Determines how much your material will be pushed up by tessellation
> * PhysMaterial : The physical material that is used for this material. It specifies which effect will be played when walking through it as well as which sound to play. To create a new one right click in the UE4 Editor and select Physics-> Physical Material. **Important:** The parent class needs to be PhysMaterial_EasyFootPrints. 

> ![create_pysmat](/uploads/1f4e74216083164f25055f9eb1294bc9/create_pysmat.png)
