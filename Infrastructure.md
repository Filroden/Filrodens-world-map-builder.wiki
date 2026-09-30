> Part of [[Map Making Tools]]

# Infrastructure

You can add two types of infrastructure:

- **Points of Interest**
- **Routes**

Once created, they are shown in the sidebar as cards. Each card has four buttons:

- **Visibility:** Set whether the feature will be visible to players, the GM or completely hidden.
- **Focus View:** Clicking this will pan the map and zoom to the feature.
- **Edit Details:** You can edit the feature's name, add a description and:
  - For Points of Interest, change the marker icon and its size.
  - For Routes, change its Quick Style, its colour, thickness and its line style (solid, dashed or dotted).
- **Delete**

Descriptions for Points of Interest are included in the Scene Journal when you export the map to a scene (see [[Map Management Tools]]). Descriptions can be styled using `<HTML>` elements, including referencing images, etc.

![Infrastructure](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-infrastructure.png)

### Edit Infrastructure

The **Edit Infrastructure** toolbar offers the following buttons and options:

- **Place Point of Interest**: Used to drop markers on the map.
- **Draw Route**: Used to draw routes (roads, sea routes, etc). Routes are made up of nodes and a smooth line is drawn connecting each node.

The remainder of the toolbar depends on which of the above two options is active:

- **Points of Interest**
  - **Select Marker Icon:** Select the icon to be used as the marker. The size of the marker can be changed inside **Edit Details** from the sidebar (see above). Custom marker icons can be added in [[Style Library]].
  - **Colour** / **Size** Set the colour and size of the icon. The font size of the initial label will be the same as the pin size.
  - To resize a marker already on the map, hold it with the mouse, then hold `Shift` and scroll (in the same steps as the size slider in **Edit Details**).

- **Routes**
  - **Snap to Points:** If enabled, route nodes will try to snap to a nearby point of interest.
  - **Quick Styles:** Apply any of your custom Quick Styles (managed in [[Style Library]]) to set the colour, thickness, and line style.
  - **Colour** / **Thickness** / **Style** Each property can be customised. All three can be changed from inside **Edit Details** (see above).

Need to restyle several infrastructure features at once? See **[[Mass Edit Visual Properties]]**.

---

Next: **[[Regions]]**.
