Author: Larissa Njejimana

This page explains how the quantum dot simulator C++ code designed with **Xilinx HLS** can be modified, synthesized and then packaged and exported as a custom IP (**I**ntellectual **P**roperty) into **Xilinx Vivado**. Lastly, this page covers bitstream generation using **Keysight PathWave FPGA** to create the firmware file to be loaded into a Keysight hardware module.

Software versions used\
(1) Xilinx Vivado and HLS 2018.3\
(2) Keysight PathWave FPGA 2021

Outline :

Table of contents
* [HLS](#HLS)
* [Vivado](#Vivado)
* [PathWave FPGA](#PathWave-FPGA)

## HLS

The HLS code for the Quantum dot simulator consists of one C++ file and its header file. A test bench is also available for simulation. The C++ code was translated from its [Python version](https://github.com/Marc-AntoineRoux/quantum-dot-emulator/blob/main/coulomb_blockade.py). To optimize the HLS design, the Python code was rewritten into [one single function](https://github.com/Marc-AntoineRoux/hvi-sweeper/blob/main/Sweeper/PathWave_FPGA_firmwares/M3100A_QD_emulator/1-DC-Sweep/Python/Python-QdotSimulator_1fx_CmConstant.py) that is emulated by the C++ code. The Python code also generates data file used as stimulus for the test bench when simulating the design. The project files are available [here](https://github.com/Marc-AntoineRoux/hvi-sweeper/tree/main/Sweeper/PathWave_FPGA_firmwares/M3100A_QD_emulator/1-DC-Sweep/HLS/2018.3) but note that the absolute paths of the files will be different.

The design takes 2 voltages as inputs (from 2 AWG channels), together with Cm, the capacitance between the dots set using an HVI memory port. These 3 inputs are the only elements that can be varied in real-time when the quantum dot emulator is running.

<img width="992" height="539" alt="image" src="https://github.com/user-attachments/assets/c4bcdacd-d45f-455d-a5a1-eea67014f4e5" />

The header file contains the emulator parameters that are set as constants. These elements may likely need to be modified/updated before generating a new bitstream, as they can't be accessed in real-time.

<img width="875" height="615" alt="image" src="https://github.com/user-attachments/assets/a51f7045-25b5-4484-95fa-4245dabba743" />

For more information on how to design and simulate with HLS, please check the Xilinx [HLS user guide](https://docs.amd.com/v/u/2018.3-English/ug902-vivado-high-level-synthesis) and [Tutorials manual](https://docs.amd.com/v/u/2018.3-English/ug871-vivado-high-level-synthesis-tutorial).

Once the source code modifications have been made and simulated, the next step is to synthesize the design by clicking on the green triangle on the figure below.

<img width="560" height="80" alt="image" src="https://github.com/user-attachments/assets/21c46794-e5b8-47e4-8322-f021c9bc47d2" />

The synthesis report shows an initial estimation of the FPGA resources required to implement our design. It also gives a hint on the timing achieved (i.e. speed, latency, ...).

<img width="569" height="825" alt="image" src="https://github.com/user-attachments/assets/e6c24724-7361-4029-843b-5372325e88e7" />

This report helps deciding if our design needs more optimization. Xilinx HLS contains various preloaded optimization directives such as the ones used in our design and shown below (lines 13 and 14) to implement a pipeline (parallelization) and force resource sharing for multiplication operation. More information on these optimization directives can be found in the [HLS user guide](https://docs.amd.com/v/u/2018.3-English/ug902-vivado-high-level-synthesis).

<img width="529" height="216" alt="image" src="https://github.com/user-attachments/assets/5858b3df-58cd-47fd-b0b7-95af7f0e0047" />

Once the design is synthesized successfully, the RTL code (_Register-Transfer Level_ code, VHDL in our case) can be generated and exported for use outside of HLS. This is launched by click on the icon shown below.

<img width="562" height="81" alt="image" src="https://github.com/user-attachments/assets/5d22c4d4-022e-48a0-91fa-215f980ce954" />

Our design will be exported as IP with VHDL used as RTL code.\
Click _OK_.

<img width="486" height="473" alt="image" src="https://github.com/user-attachments/assets/43acc74f-90aa-4a9e-af7d-acecde243360" />

The Console tab at the bottom of the page should display _"Finished export RTL."_ when the operation is finished. The code is exported in this case to _C:\\Larissa\\0-Quantum-Dot-Simulator\\1-DC-Sweep\\HLS\\2018.3\\quantum_dot_simulator\\solution1\\impl\\ip_. If we have multiple solutions in a project, the RTL is generated to the _active solution **(solutionX\\impl\\ip)**_. This folder should contain **a zip file** (e.g. **_xilinx_com_hls_quantum_dot_simulator_1_0.zip_**) which is the quantum dot emulator design code packaged as an IP so that will be added to a Vivado project.

## Vivado

Next step is opening the [Vivado project](https://github.com/Marc-AntoineRoux/hvi-sweeper/tree/main/Sweeper/PathWave_FPGA_firmwares/M3100A_QD_emulator/1-DC-Sweep/Vivado/2018.3). This project contains one VHDL file, which acts as the top module and where the Quantum-dot-Simulator IP is instantiated.

<img width="686" height="303" alt="image" src="https://github.com/user-attachments/assets/d33b0f14-b6ba-4745-b02d-5325685610c9" />

But first, our custom IP exported from HLS has to be added to the Vivado project IP catalog. This is done by clicking _Project Manager \> Settings_. In the window that appears, click on _IP \> Repository_ and then add the path where the RTL was generated by HLS (i.e _repository containing the zip file_).

<img width="1147" height="736" alt="image" src="https://github.com/user-attachments/assets/f3c8f175-b451-4bfa-bd66-8a7f2b70902c" />

If the IP already exists in the project, Vivado should prompt you to upgrade the IP following the changes. It can also be done by opening the Report IP Status.

<img width="410" height="130" alt="image" src="https://github.com/user-attachments/assets/bbd0cd71-fe82-4403-8b31-335435f4e6ea" />

A red lock should appear beside the IP with a button at the bottom to upgrade the IP.

<img width="1525" height="190" alt="image" src="https://github.com/user-attachments/assets/c873b75d-52e8-44cc-bc9b-a9e80c99b1eb" />

Click \_OK \_ to confirm the upgrade process.

<img width="575" height="359" alt="image" src="https://github.com/user-attachments/assets/5fe4932a-d6e0-4bf6-a0c1-f60384277b17" />

The report status should now show that the IP Status is up-to-date.

<img width="1181" height="196" alt="image" src="https://github.com/user-attachments/assets/bab2bb5b-f39f-4bda-bfa8-f2a8ac15700c" />

Now that the IP has been added (or updated) successfully to Vivado, it can be included in our VHDL design. To do that, click on IP catalog (Left menu), a new tab will appear listing all the IPs that are available, mostly from Xilinx. Our custom IP for Quantum-dot-simulator should listed in the User Repository section.
<img width="1525" height="190" alt="image" src="https://github.com/user-attachments/assets/3dfe36ff-dfe4-4665-927e-0a4d13871802" />


<img width="756" height="550" alt="image" src="https://github.com/user-attachments/assets/a0e71d92-36f9-48ec-b316-8e5e7f4482ea" />

Double-click on the IP to add it to the Vivado project. The component name can be changed and has to be the same used to instantiate the module in Top.vhd.\
Click _OK_.

<img width="857" height="640" alt="image" src="https://github.com/user-attachments/assets/6dc6af1e-da42-4a52-bda7-a2a724dc53e4" />

Select _Global_ and then _Generate_. The number of jobs can vary depending on PC resources. It's the number of threads used to synthesize the IP.

<img width="399" height="510" alt="image" src="https://github.com/user-attachments/assets/db270a6f-192a-4a21-85fd-db4afd2381c6" />

With the IP already embedded in Top.vhd, it now appears as its submodule, in the project hierarchy.

<img width="1079" height="269" alt="image" src="https://github.com/user-attachments/assets/21949012-142d-4f3d-aabb-461f76f4f52b" />

<img width="280" height="265" alt="image" src="https://github.com/user-attachments/assets/6d011c72-a2cf-416d-b276-f28963808188" />

<img width="652" height="255" alt="image" src="https://github.com/user-attachments/assets/0dfdc3e6-106c-4179-978a-7dbf7ca29b80" />

## PathWave FPGA

We can now move to Keysight PathWave FPGA to add the Vivado design before launching the bitstream generation. Double-click on the **.kfdk** [PathWave FPGA project](https://github.com/Marc-AntoineRoux/hvi-sweeper/tree/main/Sweeper/PathWave_FPGA_firmwares/M3100A_QD_emulator/SD1%20030408). The Vivado project can be added as an external block and then connected to PathWave FPGA native blocks.

<img width="535" height="145" alt="image" src="https://github.com/user-attachments/assets/630d616d-313f-4159-a104-352f4de62f90" />

After clicking on Add external block, go ahead and select the **.xpr** [Vivado project](https://github.com/Marc-AntoineRoux/hvi-sweeper/tree/main/Sweeper/PathWave_FPGA_firmwares/M3100A_QD_emulator/1-DC-Sweep/Vivado/2018.3) file and click on _Open_.

<img width="735" height="440" alt="image" src="https://github.com/user-attachments/assets/9bf1d5b6-052e-4e77-a6e5-f14f20a85197" />

If the block already exists, the following message will appear.\
Click _Yes_.

<img width="424" height="172" alt="image" src="https://github.com/user-attachments/assets/c3d3fe52-bdec-465e-a64d-8872246dcefa" />

The IP will then appear in PathWave FPGA IP catalog.

<img width="305" height="245" alt="image" src="https://github.com/user-attachments/assets/46d29867-4d41-416e-b743-1b226d436639" />

To add the block to the PathWave FPGA project, drag it from the IP catalog menu to the design.\
Click _Yes_.

<img width="285" height="234" alt="image" src="https://github.com/user-attachments/assets/0596bd29-8f3a-46fc-8efb-58749902e944" />

The Quantum-dot-simulator module is added and we can connect its inputs/outputs to the PathWave blocks.

<img width="850" height="483" alt="image" src="https://github.com/user-attachments/assets/53b64e76-d168-4293-8148-3095bdecaddd" />

The bitstream generation can then be launched by selecting **Project \> Generate Bit File** in the menu.\\ This process can take more than an hour depending on the design.

<img width="1424" height="586" alt="image" src="https://github.com/user-attachments/assets/d674430d-5a44-4e7c-a7c0-556e30283646" />

<img width="782" height="739" alt="image" src="https://github.com/user-attachments/assets/8d0bd14a-7bb5-4bb7-86b8-9ada4dbb3045" />

Afterwards, a **.k7z** file will be generated and will be used to program the Digitizer FPGA module in order to run the emulator in real-time.

**Note :** With complex designs, sometimes bitstream generation with PathWave FPGA won't complete (most of the time it's the routing process that fails). One way to fix this problem is by modifying PathWave FPGA synthesis, placement and routing options and parameters. There is no easy way to change the default properties loaded by default other than modifying the **.tcl** file that comes with each type of Keysight module and firmware version (e.g. _C:\\Program Files\\Keysight\\M3100A BSP\\R020102\\bsp\\script\\**sd_common_build.tcl**_). This file can be changed by opening it with administrator rights (with Notepad++ for instance).

<img width="545" height="678" alt="image" src="https://github.com/user-attachments/assets/5fc01aee-7f2f-4953-9545-d902ff80556b" />
