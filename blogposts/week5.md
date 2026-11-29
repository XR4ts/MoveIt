# MilkIt, Week 5: Making the map

**Author:** Alan Karasin Stifter

The first step when making the MilkIt project(our barista simulator) was to determine how the cafe will look like. We decided to go for a simple dinner aesthetic, which we achieved by using assets from **Retro Diner - Stylized 3D Restaurant Environment (URP)** package. From the provided assets we made use of the windows, wall textures, floors and doors. Even though the package provided its own building prefab we decided to make our own, and as such we used only the basic building blocks. 

For the drink preparation section, we decided to some higher poly assets as well as some models that would have all the bells and whistles we needed to make sure the whole proccess of preparing coffee was done justice.

After the interior was done, we added the skyline and the environment visible from the windows of the coffee shop using the assets from the **Fantasy Skybox FREE** and **SimplePoly City - Low Poly Assets**.

With what can be seen from the inside of the coffee shop done, came an idea that it would be cool if the player could explore the outside as well if he desires, as such we expanded the outside environment and made the doors openable. This was first done by using hinge joints so they could be pushed like regular doors, and later after some deliberation by making them open sideways when the player approaches.

The final result can be seen bellow.

![Outside Environment](images/EntireMap.jpg)
![Coffe counter](images/Coffe-counter.jpg)
![Coffe shop](images/Cofee-shop.jpg)
![Easter egg](images/EasterEgg.jpg)

## Encountered issues
Even though making the map is generally simple, we still encountered an issue when testing. As not all of us had headsets to test with at home, and using the simulator was often faster, we had issues with getting collisons to work with the environment, and the player could pass through walls whenever he wanted. All the objects had either the box or mesh colliders but except for the floor, the player still passed through all of them.

After some research, the problem was that the simulator when moving with wasd uses a different moving method than the player with controllers. This allowed the player, when using the simulator to pass through the objects without collision ever triggering.

To fix this we simply changed the input actions the controllers used to also use the wasd keyboard movements, and disabled them in the simulator. This would means that even in simulator we would use the controller script for movements where the collision worked properly.