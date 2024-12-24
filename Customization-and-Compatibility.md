
## Compatibility with other mods.
Other mods might add different chains (or other items). 
The mod uses the `connectiblechains:catenary_items` item tag to see items that are compatible.
This tag also extends `c:chains`, such that all chains are automatically compatible.

So, if your item is a chain, make sure it is in `c:chains`, otherwise add it to the `catenary_items` tag.

## Textures & Model
The mod has two textures it uses, the `chain` and the `knot`.
By default, the mod assumes that any given compatible item has a item texture and block texture.

It uses the item texture for the knot, and the block texture for the chain.

For the model, by default is uses `connectiblechains:cross`. However there are who other possible:
- `connectiblechains:square`
- `connectiblechains:plus`


To change this, you will need to create a model JSON file at this location using the following format.

`assets/<namespace>/models/entity/connectiblechains/<item_id>.json`
```json
{
  "textures": {
    "chain": "namespace:path_to_chain_texture",
    "knot": "namespace:path_to_knot_texture"
  },
  "model" : "namespace:name_of_model_type"
}
```
> [!NOTE]
> The models are designed to work with textures similar to the minecraft chain textures.