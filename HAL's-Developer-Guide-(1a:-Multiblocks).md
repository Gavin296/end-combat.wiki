Hello and welcome to my dev guide! This guide assumes you have read at least the first 6 parts of the official developer guide [(linked here) ](https://github.com/TheBusyBiscuit/Slimefun4/wiki/Developer-Guide) written by TheBusyBiscuit. 

In this part of the guide, we will cover how to make a multiblock with custom recipes!
## 1: Setting up the main class

We will need to do some work in your main class first, starting off with creating 2 public variables (inside your class, but outside of onEnable)

```java

public static SlimefunItemStack Hydrator;
public static RecipeType HYDRATOR_RECIPE;
```
These are our two public variables. the SlimefunItemStack is the item itself (that represents the multiblock) while the RecipeType is the recipe type that the multiblock will use. If you haven't already done so, make your custom category declared outside of onEnable() and make it public. (Not needed if you just want to use an existing category) We still need to assign the variables in onEnable() however. 

```java

Hydrator = new SlimefunItemStack("HYDRATOR", Material.WATER_BUCKET, "&1Hydrator", "", "&fRefills containers");

```

As we can see, making an item for our multiblock is as easy as making a normal item. **This item will only appear in menus, so we can set the material to anything we want, not just a block.**

Now, we must assign HYDRATOR_RECIPE (after making the Hydrator item)
```java

Hydrator = new SlimefunItemStack("HYDRATOR", Material.WATER_BUCKET, "&1Hydrator", "", "&fRefills containers");

HYDRATOR_RECIPE = new RecipeType(new NamespacedKey(SlimefunPlugin.instance, "hydrator"), Hydrator);

```
		
Now we have our recipe created. The first "hydrator" is the ID, while the "Hydrator" shows the multiblock (or item that it is represented by) for the recipes.

## 2: Creating the multiblock class

Now, we must create a new class. Name it `hydrationMachine`, and then create the class.
It will probably look like this:
```java

public class hydrationMachine {


}
```
However, first we will have to add the `extends MultiBlockMachine` to our class. It should prompt you to import it. If your IDE is underlining the class in red/showing that there is an error, ignore it for now, we need to put the rest of the class in.

```java
package me.****.****;

import me.mrCookieSlime.Slimefun.Objects.SlimefunItem.multiblocks.MultiBlockMachine;

public class HydrationMachine extends MultiBlockMachine {
    
}
```

Your file should currently look like this. Now, we will want to add this inside the class: 
```java
    public HydrationMachine(){
        super(
    Categories.MACHINES_1,
    Hydrator,
            new ItemStack[] {null, null, null,
            null, new ItemStack(Material.WET_SPONGE), null,
            new ItemStack(Material.GLASS), new ItemStack(Material.DISPENSER), new ItemStack(Material.GLASS)},
            new ItemStack[] {
        new ItemStack(Material.BUCKET, 1), new ItemStack(Material.WATER_BUCKET),
                new ItemStack(Material.DEAD_BUBBLE_CORAL_BLOCK, 4), new ItemStack(Material.BUBBLE_CORAL_BLOCK)

    },
    BlockFace.SELF
        );
}
```
Import anything it asks for you to import. After adding this inside, your class should look like this:

```java
public class HydrationMachine extends MultiBlockMachine {
    public HydrationMachine(){
        super(
                Categories.MACHINES_1,
                Hydrator,
                new ItemStack[] {null, null, null,
                        null, new ItemStack(Material.WET_SPONGE), null,
                        new ItemStack(Material.GLASS), new ItemStack(Material.DISPENSER), new ItemStack(Material.GLASS)},
                new ItemStack[] {
                        new ItemStack(Material.BUCKET, 1), new ItemStack(Material.WATER_BUCKET),
                        new ItemStack(Material.DEAD_BUBBLE_CORAL_BLOCK, 4), new ItemStack(Material.BUBBLE_CORAL_BLOCK)

                },
                BlockFace.SELF
        );
    }
}
```
This is a big function, however it can be broken down. `Categories.MACHINES_1` can be replaced with any category you want the multiblock to appear in (remember, you do **not** assign a recipe/category to the Hydrator item). The first new ItemStack[] is a 3x3 grid, indicating how you must build the multiblock. There must be a dispenser and a block directly above it (as the block above the dispenser is the one you click to use it).
The second ItemStack[] is a list of starter recipes, these are shown under the multiblock when viewed in the guide. I put in 2 recipes, which is bucket -> water bucket, and 4x dead bubble coral -> 1x alive bubble coral. 

However, it will still be giving you errors even after all of this, so we will need to add the following code in between the last and second last bracket.
```java
    @Override
    public List<ItemStack> getDisplayRecipes() {
        return recipes.stream().map(items -> items[0]).collect(Collectors.toList());
    }

    @Override
    public void onInteract(Player p, Block b) {
        Block dispBlock = b.getRelative(BlockFace.DOWN);
        Dispenser disp = (Dispenser) dispBlock.getState();
        Inventory inv = disp.getInventory();

        for (ItemStack item : inv.getContents()) {
            for (ItemStack recipeInput : RecipeType.getRecipeInputs(this)) {
                if (recipeInput != null && SlimefunUtils.isItemSimilar(item, recipeInput, true)) {
                    ItemStack output = RecipeType.getRecipeOutput(this, recipeInput);
                    Inventory outputInv = findOutputInventory(output, dispBlock, inv);

                    if (outputInv != null) {
                        ItemStack removing = item.clone();
                        removing.setAmount(recipeInput.getAmount());
                        inv.removeItem(removing);

                        craft(p, output, outputInv);
                    }
                    else {
                        SlimefunPlugin.getLocal().sendMessage(p, "machines.full-inventory", true);
                    }

                    return;
                }
            }
        }

        SlimefunPlugin.getLocal().sendMessage(p, "machines.unknown-material", true);
    }

    private void craft(Player p, ItemStack output, Inventory outputInv) {
        for (int i = 0; i < 4; i++) {
            int j = i;

            Bukkit.getScheduler().runTaskLater(SlimefunPlugin.instance, () -> {
                if (j < 3) {
                    p.getWorld().playSound(p.getLocation(), j == 1 ?  Sound.ITEM_ARMOR_EQUIP_DIAMOND : Sound.ITEM_ARMOR_EQUIP_TURTLE, 1F, j == 0 ? 1F : 2F);
                }
                else {
                    p.getWorld().playSound(p.getLocation(), Sound.ENTITY_ARROW_HIT_PLAYER, 1F, 1F);
                    outputInv.addItem(output);
                }
            }, i * 20L);
        }
    }
```

Import anything you need to, and your IDE should no longer say that there is any errors. After all of this is done, your class should look like this:
```java
public class HydrationMachine extends MultiBlockMachine {
    public HydrationMachine(){
        super(
                Categories.MACHINES_1,
                Hydrator,
                new ItemStack[] {null, null, null,
                        null, new ItemStack(Material.WET_SPONGE), null,
                        new ItemStack(Material.GLASS), new ItemStack(Material.DISPENSER), new ItemStack(Material.GLASS)},
                new ItemStack[] {
                        new ItemStack(Material.BUCKET, 1), new ItemStack(Material.WATER_BUCKET),
                        new ItemStack(Material.DEAD_BUBBLE_CORAL_BLOCK, 8), new ItemStack(Material.BUBBLE_CORAL_BLOCK)

                },
                BlockFace.SELF
        );
    }
    @Override
    public List<ItemStack> getDisplayRecipes() {
        return recipes.stream().map(items -> items[0]).collect(Collectors.toList());
    }

    @Override
    public void onInteract(Player p, Block b) {
        Block dispBlock = b.getRelative(BlockFace.DOWN);
        Dispenser disp = (Dispenser) dispBlock.getState();
        Inventory inv = disp.getInventory();

        for (ItemStack item : inv.getContents()) {
            for (ItemStack recipeInput : RecipeType.getRecipeInputs(this)) {
                if (recipeInput != null && SlimefunUtils.isItemSimilar(item, recipeInput, true)) {
                    ItemStack output = RecipeType.getRecipeOutput(this, recipeInput);
                    Inventory outputInv = findOutputInventory(output, dispBlock, inv);

                    if (outputInv != null) {
                        ItemStack removing = item.clone();
                        removing.setAmount(recipeInput.getAmount());
                        inv.removeItem(removing);

                        craft(p, output, outputInv);
                    }
                    else {
                        SlimefunPlugin.getLocal().sendMessage(p, "machines.full-inventory", true);
                    }

                    return;
                }
            }
        }

        SlimefunPlugin.getLocal().sendMessage(p, "machines.unknown-material", true);
    }

    private void craft(Player p, ItemStack output, Inventory outputInv) {
        for (int i = 0; i < 4; i++) {
            int j = i;

            Bukkit.getScheduler().runTaskLater(SlimefunPlugin.instance, () -> {
                if (j < 3) {
                    p.getWorld().playSound(p.getLocation(), j == 1 ?  Sound.ITEM_ARMOR_EQUIP_DIAMOND : Sound.ITEM_ARMOR_EQUIP_TURTLE, 1F, j == 0 ? 1F : 2F);
                }
                else {
                    p.getWorld().playSound(p.getLocation(), Sound.ENTITY_ARROW_HIT_PLAYER, 1F, 1F);
                    outputInv.addItem(output);
                }
            }, i * 20L);
        }
    }
}
```
There are only 2 changeable lines (that we will cover here) and that is `p.getWorld().playSound(p.getLocation(), Sound.ENTITY_ARROW_HIT_PLAYER, 1F, 1F);` and `p.getWorld().playSound(p.getLocation(), j == 1 ?  Sound.ITEM_ARMOR_EQUIP_DIAMOND : Sound.ITEM_ARMOR_EQUIP_TURTLE, 1F, j == 0 ? 1F : 2F);`

The first line's sound will play whenever an item from the multiblock is deposited into an output chest. The second line's sounds will play when crafting, first playing the first sound then the second sound. Change these sounds to whatever you like.

## 3: Back to the main class

Now we have finished our hydrator class, we will go back to our main class and add `new HydrationMachine().register(this);` after our two previous variable declaration lines.

It should look like this:

```java
		Hydrator = new SlimefunItemStack("HYDRATOR", Material.WATER_BUCKET, "&1Hydrator", "", "&fRefills containers");
		HYDRATOR_RECIPE = new RecipeType(new NamespacedKey(SlimefunPlugin.instance, "hydrator"), Hydrator);
		new HydrationMachine().register(this);
```
However, there is still one optional thing to do in the main class, which is add research to it. You should already be familar with adding research to items (guide #5). Add this after the 3 lines you made:
```java
		NamespacedKey hydratorID = new NamespacedKey(this, "hydrator_research");
		Research hydratorResearch = new Research(deepfreezerID, 425996, "Rehydrating Items", 10);
		hydratorResearch.addItems(SlimefunItem.getByItem(Hydrator)); 
		hydratorResearch.register();
```
Due to the fact that we never registered the Hydrator item directly, we must use SlimefunItem.getByItem to add it to the research pool.
Congratulations! You have succesfully built your first multiblock machine!
Add any new recipes to use by using the HYDRATOR_RECIPE we declared earlier.
```