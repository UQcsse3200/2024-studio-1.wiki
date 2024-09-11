# Key methods

## Describing Item Effects on the Player

### Medkit
* Increases the player's health by 100.

<img width="432" alt="Screenshot 2024-08-27 at 11 37 15 pm" src="https://github.com/user-attachments/assets/d10be56b-84b8-4ee8-9448-5db835216c24">

### Bandage:
* Increases the player's health by 20.

<img width="420" alt="Screenshot 2024-08-27 at 11 38 38 pm" src="https://github.com/user-attachments/assets/a3d4a906-5b9f-4973-a0d8-8139bf50a422">

* Uses addHealth() in CombatStatsComponent.java to update health

<img width="585" alt="Screenshot 2024-08-27 at 11 45 43 pm" src="https://github.com/user-attachments/assets/60b7e5ad-a9c9-4b5e-b0c3-160d9a211d22">

### EnergyDrink:
* `effect()`: Applies the effect to the player by adding the 'speed' vector associated with this specific energy drink type. This methods also handles updates to the UI.
* `setScalar()`: This method is called when an EnergyDrink class is first initialized. It sets the specific speed effect based on the 'speedType' parameter that was obtained previously from the specification. The 'speedType' may either be "Low", "Medium" or "High". The 'speedPercentage' (used for the UI) is a simple percentage. Whereas, the 'speed' is calculated by finding a vector which is a specific percentage of the original base speed. 
* `setIcon()`: This method is called when an EnergyDrink class is first initialized. It sets the icon of this energy drink based on the 'speedType' parameter that was obtained previously from the specification. As such, a "Low" powered energy drink is blue, "Medium" is purple and "High" is red.


### ShieldPotion:
* Provides temporary immunity by negating the next two hits.

<img width="542" alt="Screenshot 2024-08-27 at 11 48 03 pm" src="https://github.com/user-attachments/assets/0fef9ecc-bea8-4a74-9309-ef7c14f26749">


## Methods to Create Item Entities

### Creating Instances of Items:

* Uses create() method in ItemFactory.java.
` public Collectible create(String specification) {
        String type = null;
        if (specification.contains(":")) {
            //This code if mainly for the speed boost item, however, could be used for other items that have a
            //"Low", "Medium" or "High" type
            String[] split = specification.split(":", 2);
            specification = split[0];
            if (specification.equals("energydrink")) {
                // If split contains mystery disregard it and get correct item type
                if (split[1].contains(":")) {
                    String[] secondSplit = split[1].split(":", 2);
                    type = secondSplit[0];
                } else {
                    type = split[1];
                }
                //Check for valid item type
                switch (type) {
                    case "Low":
                        break;
                    case "Medium":
                        break;
                    case "High":
                        break;
                    default:
                        throw new IllegalArgumentException("Invalid item type specification: " + type);
                }
            }
        }
        if (specification.contains("energydrink") && type == null) {
            //Throw an error if energy drink item does not have an associated type
            throw new IllegalArgumentException("Energy drink must have a type. Choose: Low, Medium, High");
        }

        return switch (specification){
            case "medkit" -> createMedKit();
            case "bandage" -> createBandage();
            case "energydrink" -> createEnergyDrink(type);
            case "shieldpotion" -> createShieldPotion();
            case "syringe" -> createSyringe();
            case "armor" -> createArmor();
            case "damagebuff" -> createDamageBuff();
            default -> throw new IllegalArgumentException("Invalid item specification: " + specification);
        };
    }`

<img width="550" alt="Screenshot 2024-08-27 at 11 51 25 pm" src="https://github.com/user-attachments/assets/58d26737-fdaf-4036-9b73-1320a29bf37b">

### Creating Entities from Collectibles:

* Uses createCollectibleEntity() method in CollectibleFactory.java.

<img width="617" alt="Screenshot 2024-08-27 at 11 52 14 pm" src="https://github.com/user-attachments/assets/a32c49ce-7775-4a51-bbc1-f40b967c9d90">


## Methods to Display Items in ForestGameArea 

* Create() method used to spawn entities

<img width="315" alt="Screenshot 2024-08-27 at 11 57 00 pm" src="https://github.com/user-attachments/assets/6742af9e-da29-49e4-8ecd-4d2fb29d17ea">

* spawnBandage() , spawnMedkit() , spawnShieldPotion() , spawnCollectibleTest() added to the ForestGameArea.java to display the entities.

<img width="626" alt="Screenshot 2024-08-27 at 11 59 06 pm" src="https://github.com/user-attachments/assets/96a78544-722c-4eaa-86ec-2cf98abe0e5e">


## Methods for Player Interaction upon collision with the item 

* Implementing Pickup Action on Collision using onCollisionStart() in the ItemPickupComponent

<img width="624" alt="Screenshot 2024-08-28 at 12 04 37 am" src="https://github.com/user-attachments/assets/af00d05f-29ed-41cb-b06e-5e41df655f3f">


## Removing the Item upon Player Contact:  

* In ItemPickupComponent.java, markEntityForRemoval()

<img width="583" alt="Screenshot 2024-08-28 at 12 06 31 am" src="https://github.com/user-attachments/assets/49b80f79-8795-49ef-88b2-7706e5ce5720">

* In EntityService.java, markEntityForRemoval() , update() , disposedMarkedUpdates() , dispose() methods to dispose of the marked entities.

<img width="624" alt="Screenshot 2024-08-28 at 12 15 54 am" src="https://github.com/user-attachments/assets/28577432-3003-4388-863e-4d9a227b50b2">

<img width="394" alt="Screenshot 2024-08-28 at 12 16 09 am" src="https://github.com/user-attachments/assets/ef6e22be-0731-4a89-9dac-4a02ee8fa7cb">