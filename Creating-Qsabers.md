# RedBrumbler's Guide to creating Qsabers for beat saber on quest

![RedBrumblerBanner](https://raw.githubusercontent.com/RedBrumbler/BMBFCustomSabers/master/Guidefiles/RedBrumblerBanner.png)

Hey! it's RedBrumbler back at it again with another tutorial for beat saber sabers. This time it's about making Sabers for the QuestSaber mod that rugtveit is working on.

First off you will want to download the following unity project, as well as the unity editor for Unity version  2019.3.2f1, when installing unity, MAKE SURE that you add android platform build support, otherwise you will not be able to make sabers for the quest.

### Useful files:
- [Unity project](Link to be added later)
- [Unity 2019.3.2f1](https://unity3d.com/get-unity/download?thank-you=update&download_nid=63532&os=Win) (Windows)
- [Unity 2019.3.2f1](https://unity3d.com/get-unity/download?thank-you=update&download_nid=63532&os=Mac) (Mac)

<!-- todo add Images -->
To start you want to open the downloaded Unity project by clicking the QuestSaber file in the project folder:

![QuestsaberFile]()

After the project is loaded you will want to import your saber model into the project, by dragging it down into the assets folder.

![DragSaberIntoAssets]()

Now that your saber is inside the project, you can drag it into the scene hierarchy on the left, and make sure it is parented to the gameObject called "LeftSaber".

![DragSaberIntoObject]()

Now this is where the fun begins. You'll now want to line up the saber to the provided template to get a correct alignment in the game. the cutting edge so to speak of the saber is facing downwards, and the saber's handle is clearly shown.

![SaberAlignedInScene]()

Once you have the saber aligned you can start applying the materials to it (or do it the other way around, this really is not that important), to get the saber to do custom colors you'll have to use the provided shaders in the project, but you are of course welcome to use any other shaders.

![SaberWithMaterials]()

now that your left saber is aligned and has the materials applied, you're ready to make your right saber. If you want the same saber twice then you can just copy the saber, and flip it to make it the blue saber, and then move it under the gameObject in the scene to be under "RightSaber". If your saber is not symmetrical you will have to open it in a model program to mirror the model to make it look it's best.

![MoveBlueSaber]()

Now that your Blue saber is in the scene, you want to click back to "LeftSaber" and head to the inspector on the right, and in the top left of the inspector toggle the active state of the red saber. This way we have a clear view of the blue (Right) saber. 

![DisableLeftSaber]()

Now that we can see this saber so well, we can give the parts of this saber we initially gave the red shader materials, the blue version of these to make sure the saber will color along correctly to the games set colors. Again, you can use any shaders here instead.

![MakeSaberBlue]()

Now that we have set the sabers on their positions, it's time to re-enable the "LeftSaber" gameObject, and disable the Template gameObjects. so click on "LeftSaber" and find that same tick box again, and toggle it back on. Do the same thing for both the templates but instead of toggling on you'll toggle them off here.

![ShowFinishedHierarchy]()

With our Sabers correctly configured we can go on to exporting the Saber as a QuestSaber. Up until this point the process has been very similiar to making pc sabers, but this is where the difference is. for quest there are some special settings that need to be configured so that the saber will not cause any issues when loaded into beat saber. These settings are as follows:

- Make sure the build platform is set to android, otherwise the sabers will not load into the game as Sabers built for pc are incompatible with quest.
- Go to project settings -> player and disable multithreaded rendering
- In the same menu disable Auto Graphics API
- Again in the same place, adjust the XR settings to have Virtual Reality supported, and set Stereo Rendering Mode to single pass.

Now that these settings have been taken care of, you can head to Window -> QuestSaber exporter and fill out your info, and export the Qsaber!

![FilloutQsaberForm]()

After this you should have a completed qsaber! Now you can either upload directly to modelsaber or turn it into a filecopy mod with the following json text:

```json
{
  "coverImageFilename": "Cover.png",
  "icon": "Cover.png",
  "components": [
    {
      "Type": "FileCopyMod",
	  "SourceFileName": "SaberName.qsaber",
      "TargetRootedPathAndFileName": "/sdcard/Android/data/com.beatgames.beatsaber/files/sabers/testSaber.qsaber"
    }
  ],
  "version": "1.0.0",
  "links": {},
  "description": [
    "Mod Description"
  ],
  "gameVersion": "1.8.0",
  "platform": "Quest",
  "id": "ModID",
  "name": "Mod name",
  "author": "yourname",
  "category": "Saber"
}
```

just make sure to change SaberName.qsaber to whatever your qsaber is named! (and don't forget the other fields)