# Design Log: Week 14
**Student:** Kaashif Khan 
**Group:** 1  
**Date:** December 3rd 2026

**Last week's feedback:** Full Marks. 

---

## Part 1: The Problem

> Tonight wasn't the activity you did. In two or three sentences, say what the problem actually was.

The problem tonight was making sure the shop could reopen with the same menu, prices, and stock without bypassing the rules in our model. Saving whole objects might preserve data but it could also leave us with duplicated ingredients or skip validation when the classes change. We needed a way to rebuild the shop consistently. 

---

## Part 2: What We Ended With

> Describe what your group ended with, as of your group's last commit tonight, clearly enough that someone who wasn't in your room could rebuild it. Name the file it's in.

In BrewAndByteApplication.java, start() checks whether brew-and-byte.ser exists. If it does, it calls store.load() on the ShopStore field, which holds a SerializedShopStore. If it doesn't, ShopSetup.buildShop() creates a new shop. In SerializedShopStore.java, load() reads a SavedShop containing saved ingredients, food items, and beverages as names, prices, quantities, and ingredient names instead of model objects. It creates a new Inventory, Menu, OrderManager, and SalesReport, then uses them to construct a Shop. Next, load() calls Shop.addIngredient() for each saved ingredient. That method calls Inventory.addIngredient(), which is where each actual Ingredient object is created and stored. Shop.stockIngredient() restores its quantity. For food items, Shop.addFoodItem() calls Menu.addFoodItem() to create a FoodItem, and Shop.stockFoodItem() restores it's quantity. For beverages, the adapter looks up each customization name with Inventory.getIngredient() so the beverage reuses the existing Ingredient instance, then calls Shop.addBeverageItem(). This goes through Menu.addBeverageItem() and restores the default ingredient quantities. The MenuItem constructors also check that the price is greater than zero. Once load() returns the rebuilt Shop, BrewAndByteApplication.start() loads brew-and-byte.fxml, gets the BrewAndByteController, and calls counter.showMenu(shop). In BrewAndByteController.java, showMenu() calls Shop.getMenuItems(), which delegates to Menu.getItems() and adds each item's text to the counter window's ListView. The manager window receives the same Shop through ManagerController.connect(shop). When the application closes normally, BrewAndByteApplication.stop() calls store.save(shop) to write the menu and stock values back to the file.

---

## Part 3: One Decision That Moved or Held

> Take one decision you made alone in your sketch. Say what you chose and why it looked right at the time. Then say what happened to it tonight: what changed it, or what you heard and held against.

In my individual sketch, I tried using writeReplace() and readResolve() in MenuItem to rebuild an item through its constructor when it was loaded. I decided to choose that because I wanted the price rule to run again after a field was renamed instead of Java serialization assigning a default value without checking it. I also saved the menu and inventory together in a SavedShop, which seemed like a way to keep the shop's data in one place. During our group work, we took a different approach by putting the serialization logic inside SerializedShopStore and using saved records instead of directly saving the model objects. However, our initial implementation still saved Ingredient objects for beverage customizations. Afterward, I helped correct this so the adapter saves ingredient names and looks up the existing Ingredient instances when loading. We also corrected the save operation and added proper storage tests. I think the final approach is better because the model classes don't need to know how they're stored, and loading rebuilds the objects through the Shop facade.

---

## Part 4: Argue the Other Side

> Take the option your group didn't choose and make its strongest case, fairly enough that someone who wanted it would recognize their own argument. Then say what beat it, or that nothing did.

There's reasonable argument for making the model classes Serializable and saving the whole Shop with one writeObject(), like the library example. It would be much shorter than writing separate saved records and reconstructing every ingredient and menu item. Saving the whole connected object graph could also preserve shared references automatically. So the same ingredient would not necessarily be duplicated. If the model was stable and the carefully handled serial version compatibility and validation when reading, this could be a good solution. What beat that option for our project was the risk of relying on Java to restore object fields directly. A later field rename or structural change could make old files fail or leave fields at default values without running constructors and price checks. It would also spread persistence concerns across model classes. Our adapter adds more mapping code, but it keeps the saved format separate from the model and rebuilds objects through the same methods used elsewhere. Directly serializing Shop would be more convincing if our model was unlikely to change and we had a reliable way to validate and migrate saved objects.

---

## Part 5: What Could Break

> Name one specific thing in your design that could turn out wrong, the situation that would expose it, and what you'd need to see to find out.

One change we might make before the final submission is renaming the price field in MenuItem to something more clear such as basePriceInCents. That would affect MenuItem and the code that refers to its price, but a file saved tonight should still load if SerializedShopStore keeps the same saved record fields and continues passing the saved price to Shop.addFoodItem() or Shop.addBeverageItem(). The adapter stores the price as a number in its own records, not as a serialized MenuItem field, so an internal field rename alone shouldn't change the file format. However the risk is that someone might also change the saved record structure or loading code while making that update. To check this, I would save a shop using tonight's version, make the model change, and then load that exact old file with the new code. I would check that the menu items still have their original prices and that a zero or negative price is rejected. That test would tell us whether our separation between saved data and model classes actually protects us from this kind of change.