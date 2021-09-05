**AnimalService** is a class that you can use to modify animal objects.

```lua
include "scripts/ArluqTools1/services/AnimalService.lua"
```

## Methods

### Adoption

* `getAdoptOption(animal)` - Get whether or not an animal can be put up for adoption
  * **Param:** animal _animal_
  * **Return:** _bool_

* `setAdoptOption(animal, canBeAdopted)` - Set whether or not an animal can be put up for adoption
  * **Param:** animal _animal_
  * **Param:** canBeAdopted _bool_

### Age

* `getAge(animal)` - Get animal age, returns true if adult, false if young
  * **Param:** animal _animal_
  * **Return:** _bool_

* `getAgeString(animal)` - Get animal age as sting
  * **Param:** animal _animal_
  * **Return:** _string_

* `setAge(animal, age)` - Set animal age
  * **Param:** animal _animal_
  * **Param:** age _string_

### Bathroom

* `getBathroom(animal)` - Get animal bathroom stat
  * **Param:** animal _animal_
  * **Return:** _float_

* `setBathroom(animal, bathroom)` - Set animal bathroom stat
  * **Param:** animal _animal_
  * **Param:** bathroom _float_

### Crate

* `setCrated(animal, isCrated)` - Set animal crated status
  * **Param:** animal _animal_
  * **Param:** isCrated _bool_

### Delete

* `delete(animal)` - Delete animal
  * **Param:** animal _animal_

### Enviroment

* `getEnviroment(animal, isCrated)` - Get animal enviroment suitability
  * **Param:** animal _animal_
  * **Return:** _float_

* `getEnviroment(animal, enviroment)` - Set animal enviroment suitability
  * **Param:** animal _animal_
  * **Param:** enviroment _float_

### Exercise

### Gender

### Health

### Hunger

### Hygiene

### Pregnancy

### Privacy

### Rampage

### Release

### Rest

### Social

### Species

### Stimulation

### Super

### Thirst