# Concept: Chip Floor Consideration

## Utilization Factor and aspect ratio
* First step is to define the width and height of the core die. (physical design flow)
* Consider a netlist with 2 flops and 2 gates with above shown connections.
* Note: A “netlist” describes the connectivity of an electronic design.
* The dimensions of logic gates play a important role in the floor designing.
* Provide proper length and width to the gates.
* We are mostly interested in the dimensions of cells not wires. However, wires play an important part but we are ignoring it here.
* The core lies inside die section.
* Die which consist of core is small semiconductor material specimen on which the fundamental circuit is fabricated.
* Utilization factor = (Area occupied by netlist) / (Area occupied by the core)
* If the utilization factor is 1, then utilization is 100% (maximum).
* Aspect ratio= Height/Width

## Concepts of pre-placed cells
* If the utilization factor is 0.x %, then x% is the utilized area, and the rest of the area is unoccupied.
* We considered a combinational logic and divide the circuit into favorable cuts. Each cut part is considered a block and will be tested separately (BlackBox).
* The arrangement of these IPs is referred to as Floorplanning.
* Automated placements and routing tools place the remaining logical cells in the design
* onto the chip.
* These IPs have user-defined locations and hence placed in chip before automated placement-and-routing are called as pre-placed cells.

## De-coupling Capacitors
* Pre-placed cells should be placed in such a ka charge.
* Decoupling capacitors are added in parallel with the circuit.
* When the circuit switches, it draws the current from Cd whereas the Rl network is used to replenish the charge into Cd.

## Power Planning
* All capacitors which were charged ‘V’ volts will have to discharge ton’0’ Volts through single ‘Ground’ tap point. It will cause ‘bump’ in ‘Ground’ tap point.
* Pin Placement
* The connectivity information between the gates is coded using VHDL/Verilog language is “netlist”.

# Concept: Library Binding and Placement 
## Netlist binding and initial place design
* Bind netlist with physical cells
* In reality, there are no fixed shapes.
* Flip-flop (box or rectangle shape)
* Not gate-triangle
* The shelf is present in the form of block known as “LIBRARY”.
* It contains timing information of entire system.
* Each library contains width and height of the cell.

## Optimize placement using estimated wire-length and capacitance
* Optimize placement is the stage where we estimate wire length and capacitance and based on that we insert repeaters.
* Repeaters are buffers that will recondition your original signal and make an exact new signal.

## Find placement optimization
* The placement optimization done through proper time analysis.

## Need for libraries and characterization
* First step to convert functionality into legal hardware is referred as Logic Synthesis.
* Width and height of die is completely dependent on amount of gates and shape and sizes present in the logic synthesis step.
* After floorplanning we do placement process.
* Static Time Analysis is the last step in chip design flow.

# Concept: Cell Design and design flow
## Inputs  for cell design flow
* Standard cells- place where you keep your macro, IPs.
* Library contains AND Gate, OR Gate, Buffer, Inverter, DFF, LATCH, ICG.
* Cell design flow is divided into three parts- Inputs, Design steps and Outputs.
* Inputs- Process design kit (PDK), DAC & LVS rules, SPICE models.

## Circuit  Design Steps
* Library developer should maintain proper cell height.
* Supply voltage- should maintain proper voltage.
* Metal  layers
* PIN Location
* Draw game-length
* Therefore, three reference steps can be given as – Circuit design, Layout design and characterization.
* Outputs- CDL (Circuit Description Language)

## Layout design 
* Outputs- GDSII,LEF, extracted spice netlist (.cir)

#  Concept: General timing

## Timing threshold definitions 
* slew_low_rise_thr ->  close to zero (low)
* slew_high_rise_thr -> close to 1 (high)
* slew_low_fall_thr
* slew_high_fall_thr
* in_rise_thr
* in_fall_thr
* out_rise_thr
* out_fall_thr

## Propagation delay
Last 4 variables helps us to calculate propagation delay. 

