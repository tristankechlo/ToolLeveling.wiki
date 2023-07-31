## **THIS PAGE ONLY APPLIES TO MODVERSIONS >= 2.0.0**  
  
//TODO short description

# General Options

### min_success_chance
lower bound for the success chance of the enchantment process  
&#45; type: float  
&#45; default: 75.0  
&#45; min-value: 0.0  
&#45; max-value: 100.0  
  
### max_success_chance
upper bound for the success chance of the enchantment process  
&#45; type: float  
&#45; default: 100.0   
&#45; min-value: 0.0  
&#45; max-value: 100.0  

### required_bookshelves
what amount of bookshelves are required to reach the max_success_chance  
&#45; type: int  
&#45; default: 20  
&#45; min-value: 0  
&#45; max-value: 32  

### required_books
how many books are required to start the enchantment process  
&#45; type: int  
&#45; default: 4  
&#45; min-value: 1  
&#45; max-value: 6  

### bonus_item_more_enchantments
what item is required to increase the amount of enchantments that can be added to an item  
parsed as an ingredient, the format for this is outlined [here](https://origins.readthedocs.io/en/latest/types/data_types/ingredient/)  
&#45; type: object

### bonus_item_more_levels
what item is required to increase the amount of levels that can be added to an enchantment  
parsed as an ingredient, the format for this is outlined [here](https://origins.readthedocs.io/en/latest/types/data_types/ingredient/)  
&#45; type: object


# Default configuration
When the config is generated for the first time, it will look like this:
```json
{
    "min_success_chance": {
        "__comment": "lower bound for the success chance of the enchantment process",
        "__possibleValues": "range[0.0|100.0]",
        "value": 75.0
    },
    "max_success_chance": {
        "__comment": "upper bound for the success chance of the enchantment process",
        "__possibleValues": "range[0.0|100.0]",
        "value": 100.0
    },
    "required_bookshelves": {
        "__comment": "what amount of bookshelves are required to reach the max_success_chance",
        "__possibleValues": "range[0|32]",
        "value": 20
    },
    "required_books": {
        "__comment": "how many books are required to start the enchantment process",
        "__possibleValues": "range[1|6]",
        "value": 4
    },
    "bonus_item_more_enchantments": {
        "__comment": "what item is required to increase the amount of enchantments that can be added to the tool",
        "value": {
            "item": "minecraft:nether_star"
        }
    },
    "bonus_item_more_levels": {
        "__comment": "what item is required to increase the amount of levels that can be added to the enchantment",
        "value": {
            "item": "minecraft:enchanted_golden_apple"
        }
    }
}
```
