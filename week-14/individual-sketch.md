# Individual Sketch ��� Week 14 Round 1
**Student:** Kaashif Khan
**Date:** 12/3/2026

---

## 1. Tonight's Prompt

**Step 1: Run the case.** Here is everything that happens to the shop over three days. Nothing else happens to it.

- **Tuesday.** A shop is built with espresso (100) and oat milk (40) in stock, and the manager adds the Oat Latte: $5.25, made with espresso and oat milk. At closing, the application calls `shop.save(folder)`.
- **Wednesday.** At opening, the application calls `Shop.load(folder)`. A barista marks oat milk out, which calls `shop.markOut("oat milk")`. At closing, the application calls `shop.save(folder)`.
- **Wednesday night.** A programmer renames the field `priceInCents` in `MenuItem` to `basePriceInCents`, using IntelliJ's Rename, which fixes every line that uses it. Nothing else changes. Everything compiles, and the case's test still passes.
- **Thursday.** At opening, the application calls `Shop.load(folder)`.

Answer (a), (b) and (c), each under its letter, in exactly these shapes. Replace `yes or no` with one of them and `N` with a number.

(a) On Wednesday, after oat milk is marked out:

```
Oat Latte on the counter Wednesday: yes
Oat milk objects after loading: 2
```

The menu and inventory were saved in different files, so marking the inventory's oat milk out does not change the separate oat milk object inside the Oat Latte.

(b) On Thursday, after loading:

```
Oat Latte's price on Thursday: $0.00
The price rule ran while loading: no
```

The saved file still has a field called `priceInCents`, so the renamed `basePriceInCents` gets the default value of 0 when Java loads the object without calling the setter.

(c) A class knows the shop is saved if it has any line that's there only because the shop gets saved.

```
Classes in model that know the shop is saved: 5 of 5
```

`Ingredient`, `Inventory`, `MenuItem`, `Menu`, `Shop`.

**Step 2: Your fix.** Change the case so that after loading, each ingredient is one object; Thursday's Oat Latte is $5.25, rename and all; and loading keeps the rule that a price must be more than zero.

Write every class you added or changed in Java, in one code block. Any approach you can make work is fine. If you're not sure your idea compiles, write it anyway and put a comment on the line you're unsure of.

```java
// MenuItem.java (changed this)
public class MenuItem implements Serializable {
    private static final long serialVersionUID = 1L;

    private final String name;
    private int priceInCents;
    private final List<Ingredient> ingredients;

    public MenuItem(String name, int priceInCents, List<Ingredient> ingredients) {
        this.name = name;
        setPriceInCents(priceInCents);
        this.ingredients = List.copyOf(ingredients);
    }

    public String getName() { return name; }
    public int getPriceInCents() { return priceInCents; }

    public void setPriceInCents(int priceInCents) {
        if (priceInCents <= 0) {
            throw new IllegalArgumentException("The price must be more than zero.");
        }
        this.priceInCents = priceInCents;
    }

    public boolean isAvailable() {
        for (Ingredient ingredient : ingredients) {
            if (ingredient.isOut()) {
                return false;
            }
        }
        return true;
    }

    private Object writeReplace() {
        return new SavedMenuItem(name, priceInCents, ingredients);
    }

    private static class SavedMenuItem implements Serializable {
        private static final long serialVersionUID = 1L;

        private final String name;
        private final int savedPrice;
        private final List<Ingredient> ingredients;

        SavedMenuItem(String name, int savedPrice, List<Ingredient> ingredients) {
            this.name = name;
            this.savedPrice = savedPrice;
            this.ingredients = ingredients;
        }

        private Object readResolve() {
            return new MenuItem(name, savedPrice, ingredients);
        }
    }
}

// Shop.java (changed this)
public class Shop {
    private final Menu menu;
    private final Inventory inventory;

    public Shop(Menu menu, Inventory inventory) {
        this.menu = menu;
        this.inventory = inventory;
    }

    public void addMenuItem(String name, int priceInCents, List<String> ingredientNames) {
        List<Ingredient> recipe = new ArrayList<>();
        for (String ingredientName : ingredientNames) {
            recipe.add(inventory.get(ingredientName));
        }
        menu.add(new MenuItem(name, priceInCents, recipe));
    }

    public void changePrice(String name, int priceInCents) {
        menu.get(name).setPriceInCents(priceInCents);
    }

    public void markOut(String ingredientName) {
        inventory.get(ingredientName).markOut();
    }

    public List<MenuItem> menuItems() {
        return menu.getItems();
    }

    public List<MenuItem> availableItems() {
        return menu.availableItems();
    }

    public void save(Path folder) throws IOException {
        write(new SavedShop(menu, inventory), folder.resolve("shop.ser"));
    }

    public static Shop load(Path folder) throws IOException, ClassNotFoundException {
        SavedShop data = (SavedShop) read(folder.resolve("shop.ser"));
        return new Shop(data.menu, data.inventory);
    }

    private static void write(Object object, Path file) throws IOException {
        try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
            out.writeObject(object);
        }
    }

    private static Object read(Path file) throws IOException, ClassNotFoundException {
        try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
            return in.readObject();
        }
    }

    private static class SavedShop implements Serializable {
        private static final long serialVersionUID = 1L;

        private final Menu menu;
        private final Inventory inventory;

        SavedShop(Menu menu, Inventory inventory) {
            this.menu = menu;
            this.inventory = inventory;
        }
    } }
```

---

## 2. What I'm Not Sure About

What I'm least sure about is using `writeReplace()` and `readResolve()` to save and rebuild menu items. I would test loading after renaming the price field and also try loading an item with an invalid price to make sure the validation still works.

---

**Commit this file before group discussion begins.**