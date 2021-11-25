# How to create your own Custom Z-Comm model

Z-Comms rely on two components: Z-Comm and Z-Type Communications Device Cover (cover). To change Z-Comms' appearance, you need a cover. Similar to how on a real phone, applying a cover changes the appearance of your phone, you can do the same here.

The base model has been designed in such a way, that you do not need a separate texture for both the Z-Comm and the cover. As such, all you need is to create a custom model for both, but using the same texture.

Alright, let's begin then.

## Step 1) Create resourcepack structure
If you have any questions about creating resource packs, go to this [link.](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_resource_pack)

## Step 2) Create the folder path structure for Z-Comms.
It should look something like this:

![](https://imgur.com/sZcHVEJ.png)

Your own made content would typically go into ``custom/[your user handle]`` to avoid confusion when collaborating with other people.

## Step 3) Create the model for your Z-Comm
First, copy resource files from the mod into your resource pack if it's not there already. We will delete some of them later, but for model making purposes it's best to have them in your pack.

![](https://imgur.com/jTF3gKF.png)

Now, let's make the model itself.

## Step 4) Just the texture?
If all you want is to create a new texture, then all you need is to open ``comm_parent.json`` in your Blockbench. That will upen up the model and you can see how the textures map onto the model.

Once you have finished the texture, save it to ``textures/custom/[your user handle]``. We will be referencing the texture from there.
If you wish to make a texture for the cover separately, that is also an option.

## Step 5) Creating a model too, huh?
If any questions arise, make sure to ask people over at the Blockbench discord. You will probably need it a lot.

Once you have finished your model, save it as a json file in ``models/custom/[your user handle]``.

## Step 6) Creating your custom Z-Comm and Cover
Now, if you didn't alter how the textures map onto your models, then you'll have it easy, as the texture for a Z-Comm and cover has been made to map exactly.

In ``models/custom/[your user handle]`` create a new json file such as ``mycommv1.json``

The trick about creating custom models is that, if you set a parent, you only have to write in new code for things you want to change or add.

![](https://imgur.com/NEYMFZP.png)

In this example, the textures that Z-Comm is going to use when the cover has been applied have been changed. So they have been written into ``mycommv1.json``. ``texture_size`` has been highlighted because if you intend on changing the texture size, you might want to write that in as well to make sure the UV maps get applied properly.

In a similar way, we need to make the cover item ``mycoverv1.json``.

![](https://imgur.com/3Rw9mb2.png)

Make sure to have ``casing_parent`` rather than ``comm_parent`` on it.

Alright, now that the models are done, we can finally make them accessible.
For this reason you want to have ``comm.json`` and ``casing.json`` to be in ``models/item``.

![](https://imgur.com/7eKas0W.png)

Written like this, when you spawn in a casing with ``CustomModelData`` set to as 1 or higher, you will get this Z-Comm model after applying it to your Z-Comm.

![](https://imgur.com/8mH9nGv.png)

Same thing for the cover in ``casing.json``.

## Step 7) Test it out in game!
Run: ``/give @p zcomm:casing{CustomModelData:1}``
It should give you a cover with the new texture.

Open up your Z-Comm's inventory and apply it to see the effects.