# Calm Bomberman UI Implementation Plan

This plan details exactly what assets need to be prepared and the C++ architecture required to bring the "Cozy Pixel Art" UI concept to life in SFML.

## 1. Asset Extraction (What You Need to Prepare)
To render this in SFML, you cannot use the single mockup image. You must slice the mockup into individual, transparent `.png` files. 

### How to slice the images:
1. Open your mockup image in a tool like **Photopea** (Browser), **Paint.NET**, or **Aseprite**.
2. Select the **Magic Wand Tool** (Tolerance = 0, Anti-aliasing = OFF to avoid blurry edges).
3. Delete the background behind the character so it becomes transparent.
4. Use the crop tool to draw a tight box just around the character.
5. Go to `File -> Export As -> PNG`. (Never use JPG, it ruins pixel art!).
6. Undo the crop and repeat for the other elements.

### Required Asset List (Place in `assets/textures/`):
- `bg_marble.png` (A tileable square of the marble background - no transparency needed)
- `panel_card.png` (The empty beige card with the brown border)
- `char_gardener.png`, `char_weaver.png`, `char_curator.png` (The characters, transparent backgrounds)
- `icon_bomb_seed.png`, `icon_bomb_crystal.png`, `icon_bomb_sphere.png` (The custom bombs)
- `ui_cursor_select.png` (A small icon to show which character is currently highlighted).

## 2. Font Preparation
SFML requires a TrueType Font (`.ttf`) file to render text dynamically.

### How to get the font:
1. Go to [Google Fonts](https://fonts.google.com/) and search for pixel fonts (e.g., "Press Start 2P" or "VT323").
2. Download the font family.
3. Rename the `.ttf` file to `retro_pixel.ttf`.
4. Place it in your `assets/fonts/` folder.

## 3. Proposed UI Architecture (C++ Classes)
We will build a custom UI system within our `GameManager`'s State Machine.

### `UIElement` (Base Class)
An abstract base class for everything drawn on the UI.
- **Attributes:** `sf::Vector2f position`, `bool isVisible`
- **Methods:** `virtual void render(sf::RenderWindow& window) = 0;`, `virtual void update() = 0;`

### `UIPanel` (Inherits `UIElement`)
Represents the beige cards holding character info.
- **Attributes:** `sf::Sprite backgroundSprite`, `sf::Text titleText`, `sf::Text descriptionText`, `sf::Sprite characterSprite`.
- **Methods:** `void setHoverState(bool isHovered)` (brightens the panel or adds a glowing outline if the player is selecting it).

### `CharacterSelectState` (The Scene)
This state runs inside the `GameManager` before the actual game starts.
- **Attributes:** `std::vector<UIPanel> characterCards`, `int currentlySelectedIndex`.
- **Logic:** 
  1. Reads keyboard input (Left/Right arrows).
  2. Updates `currentlySelectedIndex` (0 for Gardener, 1 for Weaver, 2 for Curator).
  3. Calls `setHoverState(true)` on the selected card and `setHoverState(false)` on the others.
  4. If `Enter` is pressed, saves the selected character ID and transitions to the `GameplayState`.

## 4. The Rendering Pipeline
SFML draws using the "Painter's Algorithm" (whatever is drawn last appears on top). The `CharacterSelectState::render()` method will look like this:

1. **Draw Background:** Tile `bg_marble.png` across the window.
2. **Draw Title:** Render the title text at the top center using `retro_pixel.ttf`.
3. **Draw Panels:** Loop through the three `UIPanel` objects and call their `render()` methods.
4. **Draw Overlays:** Draw the custom cursor or highlight effect over the currently selected panel.
