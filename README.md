# Photography Backdrop Holder (A4 Infinity Cove Stand)

A custom-designed, 3D-printable tabletop photography backdrop bracket built for product shoots, hardware showcases, and small-object photography. By holding a standard A4 sheet of paper or cardstock in a smooth continuous curve, it eliminates harsh background horizon lines and creates a clean "infinity cove" (cyclorama) studio setup on any desk.

---

## Live 3D Demo & Files

* **Interactive 3D CAD Model (Onshape):** https://www.printables.com/model/1954303-photography-backdrop-holder-for-product-shoot
* **3D Print Files:** Included directly in this repository (`Photography backdrop holder for product shoot.step` and `Photography backdrop holder for product shoot.stl`)

---

## Screenshots & Renders
('Photography backdrop holder for product shoot.mp4')


## Tech Stack & Tools

* **CAD Software:** Onshape 
* **Export Formats:** `.STL` (for slicing/3D printing) & `.STEP` (for universal CAD inspection)
* **Time & Build Logging:** Hackatime & Hack Club Lapse
* **Target Manufacturing:** FDM 3D Printer (PLA / PETG)

---

## Dimensions & Design Specs

| Feature | Dimension | Purpose |
| :--- | :--- | :--- |
| **Paper Compatibility** | any kinda paper preferably A4 or bigger |
| **Inner Curve Radius** | 75mm | Creates a smooth background |
| **Paper Slot Width** | 1.6mm|
| **Side Wall Thickness** |2.2mm |0.4mm nozzel for rigidity|

---

## How It Was Made & Challenges Fixed

1. **Base Profile & Fillets:** I started by sketching the L-shaped side profile on a flat plane so the final part can be 3D printed lying on its side without needing support material, then applied smooth fillets to form the cyclorama curve.
2. **Fixing Over-Constrained Concentric Arcs:** While sketching the 1.6 m paper channel, drawing a second 3-point arc manually and trying to make its center point coincident with the inner curve triggered a sketch solver conflict with the existing tangent constraints. I solved this by switching to Onshape's **Offset** tool (`1.6 mm`), which generated a clean concentric curve without over-constraining the sketch.
3. **Extrude Cut & Pair Export:** After closing the ends of the offset channel, I used **Extrude (Remove)** to cut the paper slot while leaving a solid $2.2\text{ mm}$ backing wall, mirrored the bracket to create a matching left/right pair, and exported both brackets together into a single `.STL` file.

---

## How to Use / 3D Print It

1. **Download:** Grab the `.stl` file from this repository (or open the Onshape link above to customize the dimensions).
2. **Slice Settings (Recommended):**
   * **Orientation:** Place both brackets flat on their solid closed side face on the build plate.
   * **Material:** Matte PLA or PETG (matte finishes prevent light glare during shoots).
   * **Layer Height:** `0.20 mm`
   * **Walls / Perimeters:** `3` walls (gives solid strength along the $2.2\text{ mm}$ slot lips)
   * **Infill:** `15%` Gyroid or Grid
   * **Supports:** None required
3. **Assemble:** Place the left and right brackets parallel on a flat desk and slide a sheet of A4 paper or cardstock down both channels until it rests against the bottom stops.

---

## AI Disclosure

* **AI Tool Used:** Google Gemini
* **How It Was Used: used to help to counter some errors and a way of guidance no direct use of ai in the project
