# Animation Render Component 
For information oh how to invoke specific animations from the atlas file refer to [Animations](https://github.com/UQcsse3200/2024-studio-1/wiki/Animations). 
The `NPCFactory` is in charge of loading the assets for all NPC's and the base create functions for all NPC entities. 
# Sprite Sheets and Atlas Files 
Most open source sprite sheets will provide sprite sheets collated together. These will have to be split into individual frames of animation and named in the format action_index (death_1). These can then be imported into the [Texture Packer GUI](https://github.com/crashinvaders/gdx-texture-packer-gui) to produce the associated atlas file. PLEASE NOTE. A frame needs to be allocated as the default frame for any entity which has an animation render component. 

### Spritesheet found online 
![Attack](https://github.com/user-attachments/assets/26d5d44f-41f6-4ba6-addf-d627865bd816)
### Split with correct naming convention
![attack_1](https://github.com/user-attachments/assets/296dd53f-3b4a-4683-b2af-e7ddf063cf1d)
![attack_2](https://github.com/user-attachments/assets/3be3c43b-07f3-410f-afb8-0a346beef2c8)
![attack_3](https://github.com/user-attachments/assets/8a9d89bf-77af-48b4-8173-8b4a5b10c0a0)
![attack_4](https://github.com/user-attachments/assets/5c12ef5e-8b01-44cf-89b2-96402d19f342)
### Atlas and SpriteSheet 
![dog](https://github.com/user-attachments/assets/6468d959-df0f-4890-8c95-dc758a8231d6)
dog.png\
size:1024,64\
repeat:none\
attack\
index:4\
bounds:52,2,48,48\
attack\
index:3\
bounds:352,2,48,48\
attack\
index:2\
bounds:552,2,48,48\
...
# UML Diagram
![UML_Animation](https://github.com/user-attachments/assets/a2d25e62-7f2e-4414-a6ae-596656c0144d)