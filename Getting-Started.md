This page will walk you through the menu options for VTube Studio and give a brief overview of how to import and set up your Live2D model for streaming.

> **Note:** If you have a 3D model, this page DOES NOT contain information on how to set up VTube Studio to work with VSeeFace. For that, please refer to the page on "[Sending Data to VSeeFace.](https://github.com/DenchiSoft/VTubeStudio/wiki/Vtube-Studio-Settings)"

To jump to a specific section, click one of the links below:

- [Starting the App](#starting-the-app)
- [Understanding the Main Menu](#understanding-the-main-menu)
- [Importing a Live2D Model](#importing-a-live2d-model)
- [Configuring Your Model](#configuring-your-model)
- [Calibrating the Camera](#calibrating-the-camera)
- [Video Tutorial on Loading Your Model](#video-tutorial)

# Starting the App

On your smartphone, the very first time you start up VTube Studio, you'll be prompted to grant the app permission to access your media files, to take pictures, and to record video and audio. You _must_ grant these permissions in order for VTube Studio to work properly.

On both the mobile and PC versions, once the app has started, you will see two pop-up notifications. The first is a warning about potential lag issues when using a 2.4GHz WiFi connection. The second is about the default Live2D models provided with the app. If you don't want to see these notifications every time you open VTube Studio, toggle the "Don't show again" button.

# Understanding the Main Menu

The main menus for the mobile app and PC versions of VTube Studio are very similar -- you can see the slight differences between both versions below (mobile on the left, PC on the right).

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/main_menu_key.png" width="290" />
    <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/main_menu_key_pc.png" width="290" /> 
</p>

The table below describes what each menu option does. Some of the options have links to a separate wiki page where you can learn more about them.

| **Option** | **Description** | **Mobile-/PC-Only?** |
| ---------- | --------------- | -------------------- |
| Toggle Camera Preview | Turns the camera preview on/off | Mobile |
| Calibrate Camera | Calibrates the camera _without_ showing the  camera preview | Mobile |
| Change VTS Model | Opens the model selection bar | Both |
| [Take Screenshot](https://github.com/DenchiSoft/VTubeStudio/wiki/Taking-Sharing-Screenshots) | Takes a screenshot directly in the app | Both |
| Change Background | Opens the background selector | Both |
| [Items](https://github.com/DenchiSoft/VTubeStudio/wiki/Item-System) | Imports items into the scene | Both |
| [Item Scenes](https://github.com/DenchiSoft/VTubeStudio/wiki/Item-Scenes-and-Item-Hotkeys) | Sets up a collection of items that can be toggled via hotkeys | Both |
| [Web Item](https://github.com/DenchiSoft/VTubeStudio/wiki/Web-Items) | Adds an item directly into VTS through a Chromium web browser | PC |
| Lock Model Position | Locks the model in place so it can't be moved while touching the screen; does NOT disable face tracking | Both |
| Toggle Item Lock | Locks/unlocks all items in the scene | Both |
| [Settings](https://github.com/DenchiSoft/VTubeStudio/wiki/Vtube-Studio-Settings) | Opens the Settings menu | Both |
| [Steam Workshop](https://github.com/DenchiSoft/VTubeStudio/wiki/Workshop) | Opens the Steam Workshop menu | PC |
| System Log | Opens the System Log | Both |
| [VNet Settings*](https://github.com/DenchiSoft/VTubeStudio/wiki/Multiplayer) | Opens the VNet collab menu | PC |
| Collab Participants* | Opens the collab control screen | PC |

> *In order to set up multiplayer collabs directly in VTS, you must first purchase the [VNet DLC](https://store.steampowered.com/app/2384550/VTube_Studio__VNet_Multiplayer_Collab/).

You may notice there's no option to toggle the camera preview in the PC version. This is done intentionally for privacy/security reasons.

To close the app, you can double press/tap to bring up the main menu. Then go to `Settings -> General Configuration -> Close App`.

# Importing a Live2D Model

VTube Studio comes with a few example Live2D models for you to play around with. Aside from Akari, all of them belong to Live2D Inc., so if you want to use them in your streams please refer to Live2D's [Licensing Agreement](https://www.live2d.jp/en/terms/live2d-free-material-license-agreement/).

Of course, you can also load your own models into VTS! Pressing the "Change VTS Model" icon will bring up the model selection bar (see below).

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/model_selection_bar.PNG"/>
</p>

On the model selection bar, pressing the "Import your own Model" button will open a dialog with instructions on how to structure the file path for your models to import them. The file path will differ depending on what platform you're using:

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/model_data_folder.png]]

In the PC version of VTS, you can also directly open the folder you'll be putting your models into by pressing the "Open folder" button in the dialog that comes up after pressing "Import your own Model."

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/import_model_instructions.png]]

Alternatively, you can go to the `Settings` menu and navigate to `General Settings & External Connections` (first tab) -- under the "General Configuration" section, there will be a button titled "Open data folder." This button will open the `StreamingAssets` folder, which in turn contains the `Live2DModels folder` where you should put the folder containing all of your model's files.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/open_data_folder.png]]

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/streaming_assets_folder.PNG]]

Your model folder should, at minimum, contain the following:
* **model3.json** file (the model's index file)
* **.moc3** file (the model's data file)
* **physics3.json** file (the model's physics file)
* The model's **texture folder**, usually named `<model>.<resolution>`

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/model_files.png]]

For more information on these files and what they do, refer to the section on [Preparing your model for VTube Studio](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models).

If you have Live2D animations or expressions for your model, those should also be placed directly in the folder or within a subfolder. Ideally you should also include a 512x512px image file (.png or .jpg) as the model's icon that will show up in the model selection bar.

If VTube Studio is already running when you import your model, restart the program. Whenever VTS starts up it will automatically look for new Live2D models and create a VTube Studio Model (**\<Live2D-Model-Name\>.vtube.json**) file in the same folder. This file is human-readable and contains all information about your VTube Studio model setup. More info on the VTube Studio Model [here](https://github.com/DenchiSoft/VTubeStudio/wiki/Vtube-Studio-Model-File).

You should now be able to see your model in the model selection bar. If not, make sure all files are present and there are no errors in the logs.

After clicking a model, it will be loaded into the scene.

## Sending Your Model from PC to Smartphone

> **Note:** You don't need to have the model on your smartphone if you just want to use the phone for tracking, but it can be nice for making short videos for Twitter/TikTok/YouTube Shorts.

You can use the method described above to load the model onto your phone manually. However, VTube Studio can also directly send your model from your PC to your smartphone. To do so, follow these steps:

1. Load your model in VTS on your PC.
2. Connect your smartphone to your computer via WiFi (Android & iOS) or USB (iOS only).
3. On your PC, navigate to the third tab of the Settings menu in VTS (labeled "Model Settings"). Press the "Send Model to Phone" button on the right side of the screen and click "OK" on the subsequent pop-up.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/send_model_to_phone_1.png]]

If you already have the model on your smartphone, doing this will overwrite the files.

# Configuring Your Model

When loading a new model into VTube Studio for the first time, you'll be asked to run the **"Auto-Setup."** This will set the model up based on default Live2D parameter names and value ranges. You can also run Auto-Setup manually, under `Settings > Model Settings > Auto Setup`.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/auto_setup.png]]

When running the Auto-Setup, VTube Studio will automatically look for default Live2D parameters in your model. VTube Studio will assume that you have used default Live2D parameter IDs and parameter names and set up your VTube Studio accordingly. You can learn more about the default IDs [on the Live2D website](https://docs.live2d.com/cubism-editor-manual/standard-parametor-list/?locale=en_us).

If your model is not set up using the default IDs, you will have to set your model up manually. This is explained in detail in the wiki page on ["VTS Model Settings."](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings#vts-parameter-setup)

Alternatively, you can copy the setup from another model in this menu, including the parameter setup, expressions, animations and more. For more info about that, refer to the wiki page on ["Copying config between models."](https://github.com/DenchiSoft/VTubeStudio/wiki/Copy-config-between-models)

Once your model is configured, it will mirror your movement and facial expressions. If you want to move, rotate, or rescale the model, you can do so with touch gestures on your smartphone or the on-screen controls on PC.

> On iOS, you may have to open the camera preview once after installing the app before the model will move.

# Calibrating the Camera

At this point, you may want to double-check your camera calibration and note how the tracking is reflected in your model's movements. On smartphone, if you want to re-calibrate the camera, you can either press the "Calibrate Camera" button or directly press the camera preview window. If you're using a webcam on your PC, go to `Settings > Webcam, Tracking, Video & Visual Settings (second tab) > Camera ON > Calibrate`.

When calibrating your camera, make sure to keep your face at a normal distance from the camera with a neutral expression on your face. This is especially important for Android/webcam; iOS only needs calibration to reset the face direction.

If you're using VTS on your phone, once your model is set up and calibrated, you can close the camera preview at any time. There is no reason to keep it open.

Now your model is all set up, and you're ready to start streaming!

# Video Tutorial

For a step-by-step video explanation on how to load your Live2D model, check out this link:

**[VTube Studio] Loading your own Live2D Models -** https://www.youtube.com/watch?v=AssUd6EtFXw
