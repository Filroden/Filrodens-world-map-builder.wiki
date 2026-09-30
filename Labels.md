> Part of [[Map Making Tools]]

# Labels

The **Labels** tool allows you to edit existing labels and add/delete custom labels. Note that if a label is associated with another feature then the label can also be edited in that feature's main edit dialogue. The label settings remain synchronised whether they are edited on the feature or the label.

![Labels](https://github.com/Filroden/Filrodens-world-map-builder/blob/main/assets/screenshots/tool-labels.png)

1. Labels are automatically created for any vector item created using other tools, e.g., Points of Interest, routes and regions. These labels can be renamed, their styles edited and have their visibility toggled. They cannot be deleted.

2. To edit a label, click its edit button shown after its name in the sidebar. You can change its name and its style.
   > Changing the name of the label in the **Labels** tool also changes its name when inspected in the tool it belongs to if it was automatically created.

3. Individual labels can have their visibility toggled by clicking the visibility button before its name in the sidebar.
   > Hidden labels will not be exported. Use the visibility toggle to control what information you want to share, e.g., by creating a player map and a GM map.

4. Custom labels appear in their own group below the automatically generated labels. These work identically to regular labels, except they can also be deleted.

5. In edit mode, click the canvas to place a custom label, and drag any label to move it. While you hold a label, scroll to rotate it (5° at a time), or hold `Shift` and scroll to make it larger or smaller (in the same steps as the **Font Size** slider). Double-click a label to edit it.

6. To set a label's angle exactly, use the **Rotation** slider in its edit dialogue, from -180° to 180° with 0° level. Double-click the slider to make the label level again. The slider is also in the label section of the pin, route and region edit dialogues.

7. **Max Width (characters)** wraps a label onto more lines once a line would be longer than that many characters (0 means no limit). A character is the width of a "0" in the label's own font and size, so a label keeps the same line breaks when you resize it or change its font. Most letters are narrower than a "0", so a line usually fits a few more letters than the number you set, and words are never split. Maps made before version 3.0.0 stored this width in pixels; they are converted to characters when opened, rounded up so that no label wraps earlier than it did.

Quick Styles for labels are managed in [[Style Library]]. Need to restyle several labels at once? See **[[Mass Edit Visual Properties]]**.

---

Next: **[[Cartography]]**.
