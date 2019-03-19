Welcome to the theANT3000&trade;  wiki!

# GUI
All ins and outs on how to use the GUI [(gui.py)](https://github.com/Elmosnewshoes/Stigmergy/blob/master/gui.py)

## The main view
The gui contains:
 - 3 different action buttons.
   - **Replay**: Show a visualization of a previous simulation specified by the sim_id. If the full simulation has been recorded, an animation starts. If only the results are stored, a graph of the entropy development over time and the number of returning ants is shown.
   - **Copy**: clone all settings of a previous simulation specified by the sim_id into the input fields.
   - **Run**: This runs a new simulation.
- 2 simulation recording checkboxes.
   - If _recording_ is checked, all simulation steps are recorded to the database and the simulation is replay-able.
   - If _visualize_ is checked, right after the simulation is finished, the visualization is shown.
   - (Currently not implemented) If _neither_ is checked, only a live visualization is shown, no steps are logged to the database.
- The simulation ID (**sim_id**) input textfield.

![Gui layout](https://raw.githubusercontent.com/Elmosnewshoes/Stigmergy/master/Wikimedia/gui_layout_buttons_annotated.png)