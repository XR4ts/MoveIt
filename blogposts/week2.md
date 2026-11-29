# MoveIt, Week 2: Moving the furniture

**Author:** Karolina Krysiak

Starting this week we had 91 furniture prefabs at their real size, all standing on the floor the way they should. The app could only spawn the template's cubes and pyramids so far, there was no way to choose furniture prefabs. The plan for the week was to make the furniture placeable and grabbable, and give it a menu with correct pictures.

## 1. Repurposing the template

The template's cubes could already be dragged, turned and pinched, so the first step was adding three components to the furniture that the template shapes had:

- **Rigidbody** - kinematic and without gravity, so physics never pushes the furniture over
- **XRGrabInteractable** - a finger on the screen can select and hold the object
- **ARTransformer** - to turn finger gestures into moving along the detected planes, rotating and scaling

We tried this on one piece first, in a separate test scene. Once it behaved like the template shapes, the same setup went into `FurniturePrefabBuilder`, so every prefab gets it when it is built:

```csharp
var body = root.AddComponent<Rigidbody>();
body.useGravity = false;
body.isKinematic = true;

if (root.GetComponent<XRGrabInteractable>() == null)
    root.AddComponent<XRGrabInteractable>();
if (root.GetComponent<ARTransformer>() == null)
    root.AddComponent<ARTransformer>();
```

Next, a small `FurnitureCatalogSpawner` replaced the template's list of shapes with the items from our `FurnitureCatalog`. Tapping the floor now placed real furniture, but always the same piece, the first one in the list.

## 2. Turning prefabs into pictures

Taking 91 screenshots by hand is highly inefficient, so we used the Unity functionality that draws small previews of prefabs in the Project window, and `AssetPreview.GetAssetPreview` provides that image. It is asynchronous though, so the first call usually returns `null` while Unity renders the preview in the background. After building the prefabs, the builder puts every item in a queue and checks once per editor update, giving up on an item after 300 tries:

```csharp
var preview = AssetPreview.GetAssetPreview(item.gameObject);
if (preview == null)
{
    s_ThumbnailAttempts++; // not ready yet, try again next update
    return;
}
SaveThumbnail(item, preview);
```

When the image is ready, it is saved as a PNG, imported as a 256 px sprite and stored in a new `thumbnail` field on the `FurnitureItem`. Each rebuild now updates the pictures by itself.

## 3. The menu

`FurnitureSelectorUI` builds the menu from the catalog when the app starts. Each item gets a button with its thumbnail and name, and tapping one tells the spawner which piece to place next. There is also a search field that hides every button whose name doesn't contain the typed text, and a close button. Because everything comes from the catalog, adding a new model only means adding it to the JSON file and rebuilding. No UI work needed here.

<p align="center">
  <img src="images/moveit-UI.png" alt="The Furniture Catalog menu with a search field, a Cancel button and a grid of furniture thumbnails" width="260">
</p>

A small problem was that the long names wrapped onto several lines and spilled out of their buttons, so we turned off wrapping and let them end in "…" instead. And our thumbnail test script used `UnityEditor` but sat in a normal Scripts folder, which broke Android builds until we moved it into an Editor folder.

## 4. Making it fit the room

Now that the furniture could be moved around we added a few placement helpers:

- **Depth occlusion** - so real objects hide virtual furniture behind them
- **Light estimation** - so the furniture is lit like the room
- **Wall snapping** - to turn a released piece square to the nearest wall or corner
- **A size outline** - while a piece is held we added an outline on the floor, coloured by whether it is free, will snap, or overlaps a wall or other furniture

We also locked scaling as the purpose of the app is showing whether furniture in it's proper scale will fit.

One thing we noticed later: tapping the floor before choosing anything still placed the first item in the catalog. This was fixed in a later week.
