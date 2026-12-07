# cub3D

A first-person maze renderer written in C for the 42 curriculum. cub3D reads a .cub scene file and uses raycasting to turn a two-dimensional map into a textured, first-person view.

#Demo

![cub3D demo showing a corridor with green textured walls](demo.png)

## Build and run

The project includes the Linux version of MiniLibX. Building requires a C compiler (cc), GNU Make, and development libraries for X11, Xext, and zlib. Running the application requires a graphical session with access to an X11 display.

From the directory containing the Makefile, build the executable and launch the Matrix scene.

make
./cub3d maps/good/matrix.cub

To explore another scene, pass a different map to the executable.

./cub3d maps/good/minecraft.cub
./cub3d maps/good/dungeon.cub

## How rendering works

cub3D renders the scene one vertical screen column at a time. Each column gets a ray that finds the visible wall and determines how to draw its texture.

┌───────────────┐  ┌────────────┐  ┌──────────────────────┐  ┌───────────────────────┐  ┌────────────────────┐  ┌─────────────────┐
│ Screen column │  │ Cast a ray │  │ Find a wall with DDA │  │ Calculate wall height │  │ Sample the texture │  │ Draw the pixels │
└┬──────────────┘  └┬─┬─────────┘  └┬─┬───────────────────┘  └┬─┬────────────────────┘  └┬─┬─────────────────┘  └┬────────────────┘
 │                  ▲ │             ▲ │                       ▲ │                        ▲ │                     ▲
 │                  │ │             │ │                       │ │                        │ │                     │
 │                  │ │             │ │                       │ │                        │ │                     │
 │                  │ │             │ │                       │ │                        │ │                     │
 └──────────────────┘ │             │ │                       │ │                        │ │                     │
                      │             │ │                       │ │                        │ │                     │
                      └─────────────┘ │                       │ │                        │ │                     │
                                      │                       │ │                        │ │                     │
                                      └───────────────────────┘ │                        │ │                     │
                                                                │                        │ │                     │
                                                                └────────────────────────┘ │                     │
                                                                                           │                     │
                                                                                           └─────────────────────┘

### 1. Follow a ray through the map

Think of the map as a grid viewed from above. Each cell is a square one unit wide.

A ray starts at the player's position and follows a direction vector. Any point along it can be calculated using a parameter t.

x(t) = player_x + t × ray_dir_x
y(t) = player_y + t × ray_dir_y

At t = 0, the ray is at the player. Increasing t moves it farther along its direction.

For example, place the player at (2.5, 3.25) and use a ray direction of (1, 0.5).

x(t) = 2.5  + t
y(t) = 3.25 + 0.5 × t

The player is inside cell (2, 3). The next vertical boundary is x = 3, and the next horizontal boundary is y = 4.

This Mermaid diagram uses features the terminal renderer doesn't support.
flowchart TD
    P["Player at (2.5, 3.25)"]
    P --> X["Reach x = 3<br/>t = (3 - 2.5) / 1 = 0.5"]
    P --> Y["Reach y = 4<br/>t = (4 - 3.25) / 0.5 = 1.5"]
    X --> C["Cross the x boundary first<br/>Enter cell (3, 3)"]
    C --> H["If this cell is a wall<br/>Hit position = (3, 3.5)"]

    style P fill:#dbeafe,stroke:#2563eb,color:#111827
    style X fill:#dcfce7,stroke:#16a34a,color:#111827
    style H fill:#fef3c7,stroke:#d97706,color:#111827

### 2. Find the first wall with DDA

The digital differential analyzer (DDA) algorithm advances through the map by crossing the nearest grid boundary.

| Variable | Meaning |
|---|---|
| map_x, map_y | Current map cell |
| step_x, step_y | Direction through the grid, either -1 or +1 |
| side_dist_x, side_dist_y | Ray parameters for the next x and y boundaries |
| delta_dist_x, delta_dist_y | Parameter increments between successive boundaries of the same orientation |
| side | 0 for an x-boundary crossing, 1 for a y-boundary crossing |

With the usual reciprocal initialization, the increments are calculated as follows.

delta_dist_x = 1 / abs(ray_dir_x)
delta_dist_y = 1 / abs(ray_dir_y)

A zero direction component requires handling during initialization because the ray never crosses boundaries along that axis.

perform_dda compares the next crossings and advances along the axis with the smaller value.

┌─────────────────────────────────┐
│ ◇ side_dist_x < side_dist_y?    │
│                                 ├──Yes───┐
│                                 ├──No────╪─┐
│                                 ├◄───────╪─╪─────┐
└─────────────────────────────────┘        │ │     │
                                           │ │     │
                                           │ │     │
┌─────────────────────────────────┐        │ │     │
│ Add delta_dist_x to side_dist_x │        │ │     │
│ Move map_x by step_x            │        │ │     │
│ Set side = 0                    │        │ │     │
│                                 ├◄───────┘ │     │
│                                 ├──────────╪─┐   │
└─────────────────────────────────┘          │ │   │
                                             │ │   │
                                             │ │   │
┌─────────────────────────────────┐          │ │   │
│ Add delta_dist_y to side_dist_y │          │ │   │
│ Move map_y by step_y            │          │ │   │
│ Set side = 1                    │          │ │   │
│                                 ├◄─────────┘ │   │
│                                 ├────────────╪─┐ │
└─────────────────────────────────┘            │ │ │
                                               │ │ │
                                               │ │ │
┌─────────────────────────────────┐            │ │ │
│ ◇ Does is_hit return true?      │            │ │ │
│                                 ├◄───────────┘ │ │
│                                 ├◄─────────────┘ │
│                                 ├──No────────────┘
│                                 ├──Yes─────────────┐
└─────────────────────────────────┘                  │
                                                     │
                                                     │
┌─────────────────────────────────┐                  │
│ Stop traversal                  │                  │
│                                 ├◄─────────────────┘
└─────────────────────────────────┘

After each step, is_hit checks the entered cell. It stops at a wall ('1'), a space, or an invalid map position.

In the running example, if cell (3, 3) is a wall, the ray stops at (3, 3.5) with t = 0.5.

### 3. Calculate the wall distance

calculate_wall_distance calculates the ray parameter at the boundary where the hit occurred.

For an x boundary, the calculation is equivalent to the following.

boundary_x = map_x + (1 − step_x) / 2

perp_wall_dist = (boundary_x − player_x) / ray_dir_x

The correction selects the face through which the ray entered the wall cell.

| Movement | Correction | Boundary |
|---|---:|---|
| Right, step_x = +1 | 0 | map_x |
| Left, step_x = -1 | 1 | map_x + 1 |

This comes from rearranging the ray equation.

hit_x = player_x + t × ray_dir_x

t = (hit_x − player_x) / ray_dir_x

For a y boundary, the code applies the same calculation using y coordinates and step_y.

In the running example:

perp_wall_dist = (3 − 2.5) / 1 = 0.5

With the standard camera construction, the forward vector has length one and the camera plane is perpendicular to it. Rays combine that forward vector with a sideways camera-plane offset. Under these conditions, t equals the hit's depth along the viewing direction, which is the distance used for projection.

### 4. Project the wall onto the screen

The renderer converts depth into a vertical wall height.

line_height = (int)(WIN_HEIGHT / perp_wall_dist);

As the distance doubles, the projected height halves.

For a window height of 600 pixels:

┌─────────┐  ┌─────────────────┐  ┌─────────┐  ┌─────────────────┐  ┌─────────┐  ┌─────────────────┐
│ Depth 1 │  │ 600 pixels tall │  │ Depth 2 │  │ 300 pixels tall │  │ Depth 4 │  │ 150 pixels tall │
└┬────────┘  └┬────────────────┘  └┬────────┘  └┬────────────────┘  └┬────────┘  └┬────────────────┘
 │            ▲                    │            ▲                    │            ▲
 │            │                    │            │                    │            │
 │            │                    │            │                    │            │
 │            │                    │            │                    │            │
 └────────────┘                    │            │                    │            │
                                   │            │                    │            │
                                   └────────────┘                    │            │
                                                                     │            │
                                                                     └────────────┘

The code centers the wall slice vertically.

draw_start = -line_height / 2 + WIN_HEIGHT / 2;
draw_end = line_height / 2 + WIN_HEIGHT / 2;

A 300-pixel wall slice in a 600-pixel window has calculated bounds of 150 and 450.

One screen column

y = 0      ┌────────────┐
           │  Ceiling   │
           │            │
y = 150    ├────────────┤  ← draw_start
           │            │
           │    Wall    │
y = 300    │            │  ← Screen center
           │            │
y = 450    ├────────────┤  ← draw_end
           │            │
           │   Floor    │
y = 599    └────────────┘

Nearby walls can extend beyond the window. The code clips draw_start to at least 0 and draw_end to at most WIN_HEIGHT - 1.

### 5. Select the texture column

calculate_texture_x determines where the ray landed along the wall face.

For an x-boundary hit, the y coordinate gives the position along the face.

wall_x = player_y + perp_wall_dist * ray_dir_y;

For a y-boundary hit, the code uses the x coordinate.

wall_x = player_x + perp_wall_dist * ray_dir_x;

The code keeps the fractional part to obtain a position across one wall tile.

wall_x -= floor(wall_x);

In the running example:

hit_y = 3.25 + 0.5 × 0.5 = 3.5

wall_x = 3.5 − floor(3.5) = 0.5

Position across the wall face

0.0                  0.5                  1.0
 ├────────────────────●────────────────────┤
                    Ray hit

Multiplying this fraction by the texture width gives a texture column.

tex_x = (int)(wall_x * TEX_WIDTH);

For a 64-pixel-wide texture:

tex_x = int(0.5 × 64) = 32

The code reverses the texture column for two wall orientations.

if (side == 0 && ray_dir_x > 0)
    tex_x = TEX_WIDTH - tex_x - 1;
if (side == 1 && ray_dir_y < 0)
    tex_x = TEX_WIDTH - tex_x - 1;

The running example satisfies the first condition, so its final texture column is 64 − 32 − 1 = 31.

### 6. Map texture rows to screen pixels

The following illustrates texture sampling in a MiniLibX image-buffer renderer.

For a wall slice, the screen column x and texture column tex_x stay fixed. Drawing proceeds downward through screen rows, sampling the corresponding texture rows.

The sampling step depends on the texture height and projected wall height.

texture_step = texture_height / projected_wall_height

This division uses floating-point arithmetic. For a 64-pixel texture stretched across a 128-pixel wall slice:

texture_step = 64.0 / 128 = 0.5

Each texture row supplies two screen pixels. If the wall begins at screen row 100:

This Mermaid diagram doesn't fit the current terminal width.
flowchart LR
    T0["Texture row 0"] --> S0["Screen row 100"]
    T0 --> S1["Screen row 101"]
    T1["Texture row 1"] --> S2["Screen row 102"]
    T1 --> S3["Screen row 103"]
    T2["Texture row 2"] --> S4["Screen row 104"]
    T2 --> S5["Screen row 105"]

Clipping preserves the position within the full projected wall.

texture_position = (screen_y − unclipped_wall_top) × texture_step
texture_y = floor(texture_position)

If the wall starts at y = -20, visible row 0 is already 20 pixels down the wall. At a sampling step of 0.5, drawing begins at texture row 10.

### 7. Write each pixel's color

An image buffer stores rows of pixels in memory. The address of screen pixel (x, y) is calculated using the image's row stride and pixel size.

bytes_per_pixel = bits_per_pixel / 8

pixel_address = image_address
              + y × line_length
              + x × bytes_per_pixel

line_length is the number of bytes between the starts of consecutive rows. The first offset selects the row, and the second selects a pixel within that row.

This Mermaid diagram doesn't fit the current terminal width.
flowchart LR
    A["Start of image memory"] -->|"y × line_length bytes"| B["Start of row y"]
    B -->|"x × bytes_per_pixel bytes"| C["Pixel at (x, y)"]
    C --> D["Write its color"]

For a 32-bit image, each pixel occupies four bytes. With a row stride of 3,200 bytes, pixel (10, 5) begins at:

offset = 5 × 3200 + 10 × 4
       = 16040 bytes

The pixel's position determines its color.

| Screen region | Color |
|---|---|
| Above the wall | Ceiling color |
| Inside the wall slice | Sample from the selected wall texture |
| Below the wall | Floor color |

Colors are written using the image's pixel format. Texture reads use the texture image's own row stride and pixel size.

After the frame is filled, mlx_put_image_to_window can display it. Moving or rotating the player changes the rays used to produce the next frame.

## Maps and validation

maps/good/ contains playable scenes and test maps for player placement, textures, and whitespace.

maps/bad/ contains intentionally invalid inputs for exercising the parser's error handling.

| Map | Test case |
|---|---|
| maps/bad/color_invalid_rgb.cub | Invalid RGB color |
| maps/bad/textures_missing.cub | Missing texture configuration |
| maps/bad/player_multiple.cub | Multiple player starts |
| maps/bad/wall_hole_north.cub | Opening in the northern map boundary |

Run an invalid map the same way as a playable scene.

./cub3d maps/bad/player_multiple.cub

## Project layout

| Path | Purpose |
|---|---|
| main.c, cleanup.c | Program entry point and resource cleanup |
| include/cub3d.h | Shared project declarations |
| parsing/ | Scene configuration, colors, textures, map validation, and player setup |
| parsing/libft/ | C utility functions used by the parser |
| rendering/ | Raycasting, drawing, input, movement, rotation, and collisions |
| maps/good/, maps/bad/ | Playable scenes and parser test cases |
| textures/custom/, textures/school/ | XPM texture assets |
| mlx/ | Bundled Linux MiniLibX graphics library |
| Makefile | Build and cleanup rules |

## Make targets

| Command | Action |
|---|---|
| make | Build the required libraries and the cub3d executable |
| make clean | Remove project object files and run the parser, libft, and MiniLibX cleanup targets |
| make fclean | Run clean, remove cub3d, and run the parser and libft full-cleanup targets |
| make re | Run fclean followed by all |