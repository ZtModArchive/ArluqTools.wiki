**AnimalService** is a class that you can use to modify animal objects.

## Example Usage

```lua
-- ArluqTools1.1 example
-- This example turns all animals in the zoo into babies.
include "scenario/scripts/entity.lua"
include "scenario/scripts/token.lua"
include "scenario/scripts/ui.lua"
include "scenario/scripts/misc.lua"

include "scripts/ArluqTools1-1/services/AnimalService.lua"

function Main(args)
    local animalList = findType("animal")

    -- Loop over each animal
    local numAnimal = table.getn(animalList)
    for i = 1, numAnimal, 1 do
        local animal = resolveTable(animalList[i].value)

        -- use AnimalService to set age to Young
        AnimalService.setAge(animal, "Young")
    end
end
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

* `getEnviroment(animal)` - Get animal enviroment suitability
  * **Param:** animal _animal_
  * **Return:** _float_

* `getEnviroment(animal, enviroment)` - Set animal enviroment suitability
  * **Param:** animal _animal_
  * **Param:** enviroment _float_

### Exercise

* `getExercise(animal)` - Get animal exercise stat
  * **Param:** animal _animal_
  * **Return:** _float_

* `setExercise(animal, exercise)` - Set animal exercise stat
  * **Param:** animal _animal_
  * **Param:** exercise _float_

### Gender

* `getGender(animal)` - Get animal gender, returns true if male, false if female
  * **Param:** animal _animal_
  * **Return:** _bool_

* `getGenderString(animal)` - Get animal gender as sting
  * **Param:** animal _animal_
  * **Return:** _string_

* `setGender(animal, gender)` - Set animal gender
  * **Param:** animal _animal_
  * **Param:** gender _string_

### Health

* `getHealth(animal)` - Get animal health
  * **Param:** animal _animal_
  * **Return:** _float_

* `setHealth(animal, health)` - Set animal health
  * **Param:** animal _animal_
  * **Param:** health _float_

### Hunger

* `getHunger(animal)` - Get animal hunger
  * **Param:** animal _animal_
  * **Return:** _float_

* `setHunger(animal, hunger)` - Set animal hunger
  * **Param:** animal _animal_
  * **Param:** hunger _float_

### Hygiene

* `getHygiene(animal)` - Get animal hygiene
  * **Param:** animal _animal_
  * **Return:** _float_

* `setHygiene(animal, hygiene)` - Set animal hygiene
  * **Param:** animal _animal_
  * **Param:** hunger _float_

### Pregnancy

* `getPregnant(animal)` - Get if animal is pregnant
  * **Param:** animal _animal_
  * **Return:** _bool_

* `setPregnant(animal, isPregnant)` - Set animal pregnancy
  * **Param:** animal _animal_
  * **Param:** isPregnant _bool_

### Privacy

* `getPrivacy(animal)` - Get animal privacy
  * **Param:** animal _animal_
  * **Return:** _float_

* `setPrivacy(animal, privacy)` - Set animal privacy
  * **Param:** animal _animal_
  * **Param:** privacy _float_

### Rampage

* `getRampage(animal)` - Get animal rampage status
  * **Param:** animal _animal_
  * **Return:** _bool_

* `triggerRampage(animal)` - Trigger a rampage
  * **Param:** animal _animal_

### Release

* `getReleaseOption(animal)` - Get whether or not an animal can be released to the wild
  * **Param:** animal _animal_
  * **Return:** _bool_

* `setReleaseOption(animal, canBeReleased)` - Set whether or not an animal can be released to the wild
  * **Param:** animal _animal_
  * **Param:** canBeReleased _bool_

### Rest

* `getRest(animal)` - Get animal rest
  * **Param:** animal _animal_
  * **Return:** _float_

* `setRest(animal, rest)` - Set animal rest
  * **Param:** animal _animal_
  * **Param:** rest _float_

### Social

* `getSocial(animal)` - Get animal social stat
  * **Param:** animal _animal_
  * **Return:** _float_

* `setSocial(animal, social)` - Set animal social stat
  * **Param:** animal _animal_
  * **Param:** social _float_


### Species

* `getSpecies(animal)` - Get animal species
  * **Param:** animal _animal_
  * **Return:** _string_

* `setSpecies(animal, species)` - Set animal species
  * **Param:** animal _animal_
  * **Param:** species _string_

### Stimulation

* `getStimulation(animal)` - Get animal stimulation
  * **Param:** animal _animal_
  * **Return:** _float_

* `setStimulation(animal, stimulation)` - Set animal stimulation
  * **Param:** animal _animal_
  * **Param:** stimulation _float_

### Super

* `getSuper(animal)` - Get animal super status as a boolean
  * **Param:** animal _animal_
  * **Return:** _bool_

* `getSuperString(animal)` - Get animal super status as sting
  * **Param:** animal _animal_
  * **Return:** _string_

* `setSuper(animal, isSuper)` - Set animal super status
  * **Param:** animal _animal_
  * **Param:** isSuper _bool_

### Thirst

* `getThirst(animal)` - Get animal thirst
  * **Param:** animal _animal_
  * **Return:** _float_

* `setThirst(animal, thirst)` - Set animal thirst
  * **Param:** animal _animal_
  * **Param:** thirst _float_