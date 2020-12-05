Nourish assigns nutrients to foods using Minecraft tags. This can be easily added to or modified using datapacks or KubeJS.

### Datapack
* Create a datapack (see Minecraft Wiki if unfamiliar with the basics)
* In your datapack folder, create folders to `data/nourish/tags/items`
* To add values to a nutrient, create a file called `[nutrient-name].json` for instance, if you want to add more fruits you would create `fruit.json`
* Add whatever items you want to the tag list, you can see what foods are added by default and how tags are formatted [here](https://github.com/emilyalexandra/nourish/tree/master/src/main/resources/data/nourish/tags/items)

### KubeJS
* Navigate to your `.minecraft/kubejs` folder
* Create folders to `data/nourish/tags/items`
* To add values to a nutrient, create a file called `[nutrient-name].json` for instance, if you want to add more fruits you would create `fruit.json`
* Add whatever items you want to the tag list, you can see what foods are added by default and how tags are formatted [here](https://github.com/emilyalexandra/nourish/tree/master/src/main/resources/data/nourish/tags/items)

### Note
Minecraft is very finicky with its tags, and if you get a single typo in a tag value, it'll ignore the entire tag, check the console when you load a world with this datapack to see if it throws and error, and if it does, you can correct the typo, otherwise your tag will be ignored.